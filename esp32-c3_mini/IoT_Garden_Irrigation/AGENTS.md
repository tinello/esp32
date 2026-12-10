# AGENTS.md - IoT_Garden_Irrigation

Firmware ESP-IDF (C) para un **ESP32-C3 super mini (4MB)** que controla el riego de un jardin:
abre un solenoide y enciende una bomba segun una agenda interna (crontab), con la hora
sincronizada por SNTP, y expone el estado por HTTP (JSON, solo lectura).

## Stack y build

- PlatformIO (`platform = espressif32`, `framework = espidf`, `board = esp32-c3-devkitm-1`).
  Config en `platformio.ini`; CMake de IDF en `CMakeLists.txt` y `src/CMakeLists.txt`.
- `src/CMakeLists.txt` usa `FILE(GLOB_RECURSE ...)` sobre `src/*.*`: un `.c` nuevo en `src/` se
  compila solo, sin registrarlo.
- Las credenciales Wi-Fi entran **por variables de entorno al compilar** y se inyectan como
  macros (`-D WIFI_SSID`, `-D WIFI_PASSWORD`, ver `build_flags`). Exportarlas antes de
  compilar. Si la variable no esta, PlatformIO expande `${sysenv.X}` a vacio y las macros
  quedan como `""` (el fallback `UNKNOWN_SSID` de `main.c` solo aplica si la macro no existe,
  cosa que con este `platformio.ini` no pasa).
- Compilacion condicional: se usa el preprocesador de C (`#ifdef` / `#if`) con macros de
  `build_flags`. Para activar un bloque segun una variable de entorno, usar un script
  `extra_scripts = pre:...py` que haga `env.Append(BUILD_FLAGS=["-DFEATURE_X"])` si la variable
  vale lo esperado (probado con `pio run`).
  - `export WIFI_SSID=mi-ssid WIFI_PASSWORD=mi-clave`
- Comandos (CLI de PlatformIO):
  - `pio run` compila
  - `pio run -t upload` graba
  - `pio device monitor` monitor serie (115200)
  - `pio run -t menuconfig` configura el sdkconfig
- Flash 4MB (`board_upload.flash_size`), tabla de particiones `C3_partitions.csv`: nvs,
  otadata, `app0` (ota_0, 3MB), spiffs (0xe0000), coredump.
- `sdkconfig.esp32-c3-devkitm-1` esta versionado y es generado (preferir `menuconfig`). Debe
  coincidir con `platformio.ini`: `CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y` y tabla de particiones
  custom `C3_partitions.csv`. Si PlatformIO imprime `Flash memory size mismatch`, el sdkconfig
  quedo desalineado con `board_upload.flash_size`.
- Placa real: ESP32-C3 **super mini** de 4MB (no es un DevKitM-1; se usa su definicion de board
  por compatibilidad).
- No hay tests automaticos (`test/` solo tiene el README de plantilla). Verificar compilando,
  grabando y consultando los endpoints con `curl`.

## Hardware (GPIO, `src/main.c`)

- GPIO8: LED de estado integrado, **activo en bajo** (0 enciende, 1 apaga). Comparte pin con
  SDA (I2C) y es pin de strapping: no conectar un dispositivo I2C ahi.
- GPIO0: solenoide (1 = abierto).
- GPIO1: bomba (1 = encendida).
- Los tres arrancan en nivel de reposo (LED apagado, solenoide y bomba en 0).

Alimentacion en produccion (detalle en `README.md`):

- Recomendado: 5 V al pin `5V` y GND al pin `G` (regulador de 3,3 V de la placa), fuente
  estable de al menos 1 A. Alternativa: 3,3 V regulados al pin `3.3`. Nunca 5 V al pin `3.3`.
- No energizar por los pines con el USB-C conectado (el `5V` suele ir al VBUS sin diodo).
- Bomba y solenoide con fuente propia via MOSFET o rele, GND comun y diodo de rueda libre. Los
  GPIO son de 3,3 V y no toleran 5 V.
- Pull-down de ~10 kohm en la entrada de GPIO0 y GPIO1 (flotan durante el boot y el reset). Al
  mover una salida a otro pin, evitar los de strapping (GPIO2, GPIO8, GPIO9).

Seguridad: son salidas que mueven agua. Cualquier cambio en `irrigation.c` o en los pines
debe garantizar que la bomba y el solenoide terminan apagados, tambien ante errores o reinicios.

## Arquitectura

Secuencia de `app_main` (`src/main.c`):

1. Log level verbose, configura GPIOs, espera 4 s (para el monitor serie).
2. Inicializa NVS.
3. `wifi_init_sta()` y espera **fija** de 20 s (no espera el evento GOT_IP).
4. `irrigation_init()` + `initialize_irrigation_periodic_check()` (timer de 1 s).
5. `start_webserver()` (puerto 80 por defecto de `HTTPD_DEFAULT_CONFIG`).
6. `initialize_sntp()` (`pool.ntp.org`), `TZ="CST+3"` (UTC-3, el signo POSIX esta invertido),
   `get_time_from_sntp()` (bloquea hasta ~18 s).
7. `initialize_crontab_periodic_check()` (timer de 800 ms).
8. Bucle `vTaskDelay(30 s)`.

Modulos (cada uno `.c` + `.h` en `src/`):

- `types.h`: tipos compartidos (`irrigation_t`, `irrigation_state_t`, `ScheduledTask`,
  `crontab_tasks_t`).
- `wifi.c`: modo STA, reconexion infinita en `STA_DISCONNECTED`, hostname `ESP32-C3 mini oled`.
- `sntp.c`: SNTP en modo poll. `initialize_sntp_periodic_sync()` esta declarada en `sntp.h`
  pero no implementada.
- `crontab.c`: `esp_timer` periodico que compara hora local con `tasks[]` y pone
  `irrigation->state = START` si coincide **y** el estado es `WAITING`.
- `irrigation.c`: maquina de estados avanzada por un `esp_timer` de 1 s.
- `webserver.c`: handlers HTTP; reciben `crontab_tasks_t*` por `user_ctx`.

### Agenda (`ScheduledTask`)

`day_of_week` (0=Domingo..6=Sabado), `hour`, `minute`, `second`; **-1 = comodin**. El array
`tasks[]` esta hardcodeado en `main.c`. Hoy tiene dos tareas de prueba (todos los minutos, en
los segundos 0 y 30), y los comentarios que las acompanan (lunes 10:34, mediodia) no coinciden
con los valores.

### Maquina de estados de riego

`WAITING -> START -> DELAY_TO_SOLENOID_ON -> SOLENOID_ON -> DELAY_TO_PUMP_ON -> PUMP_ON ->
DELAY_TO_IRRIGATION -> PUMP_OFF -> DELAY_TO_SOLENOID_OFF -> SOLENOID_OFF ->
DELAY_TO_PUMP_REFRESH -> FINISH -> WAITING`

- Un paso por segundo; los `delayTo*` son **segundos** y valen 5 cada uno (valores de prueba,
  se repiten en `irrigation_init()` y en el estado `FINISH`: cambiarlos en ambos lados).
- El LED se prende en `START` y se apaga en `FINISH`.
- `/get_irrigation` devuelve el ordinal del enum (0=WAITING ... 11=FINISH).

## API HTTP (solo GET, JSON)

- `/` -> `{healthy, version}`
- `/get_irrigation` -> estado y delays restantes
- `/get_scheduled` -> lista de tareas programadas

Contrato en `contract.yaml` (OpenAPI 3.0) y tabla en `README.md`: actualizar ambos si cambia un
endpoint. El contrato declara `AuthorizationHeader`, pero el firmware **no implementa
autenticacion**. El JSON se arma a mano con `snprintf`/`strncat`; `/get_scheduled` usa un buffer
de 128 bytes y se trunca con mas de 2 tareas (agrandarlo al sumar tareas).

## Convenciones

- C con APIs de ESP-IDF; logs con `ESP_LOGx` y un `TAG` por modulo.
- Funciones en `snake_case`; campos de structs en `camelCase` (`delayToSolenoidOn`); claves
  JSON en `snake_case`.
- Comentarios en espanol o ingles segun el archivo: respetar el idioma del archivo.
- Headers con `#pragma once` (`crontab.h`, `wifi.h` y `sntp.h` aun no lo tienen).
- Los callbacks de `esp_timer` deben ser cortos y no bloquear (watchdog de tarea a 5 s).
- Mantener el repo sin secretos: las credenciales Wi-Fi solo por entorno.

## Deuda tecnica conocida

- `src/wifi.c` (cambio sin commitear al momento de este analisis) **loguea `WIFI_PASSWORD`**;
  ademas la clave queda embebida en el binario. No commitear ese log ni compartir salidas del
  monitor serie.
- `irrigation_t` se lee y escribe desde dos timers y desde el servidor HTTP sin sincronizacion
  (sin mutex ni atomicos).
- La agenda no se puede cambiar en runtime (requiere recompilar) y el fallback de zona horaria
  esta fija en `CST+3`.
- El timer del crontab corre cada 800 ms y compara el segundo exacto: puede saltear un segundo
  o verlo dos veces (el guard `state == WAITING` evita el doble disparo).
- Restos de plantilla: `TAG = "HTTP_SERVER_EXAMPLE"` en `main.c`, hostname `ESP32-C3 mini oled`,
  `get_and_print_client_ip()` sin uso en `webserver.c`.
