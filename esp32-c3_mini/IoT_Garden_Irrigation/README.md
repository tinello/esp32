# IoT Garden Irrigation

- To start, syncronice date with SNTP.
- Crontab with irrigation task.
- Webserver:
    - Service info
    - Irrigation Stated
    - List of schedule task


## Requirements

### Environment variables:

 - WIFI_SSID=my-wifi-ssid
 - WIFI_PASSWORD=my-wifi-password


## Development

### Visual Studio Code Extensions:

 - PlatformIO IDE (https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)



## Hardware

## Diagrama de pines — ESP32-C3 Super Mini (4MB flash). Pinout:


```
                                      [ USB-C ]
                                   +-------------+
                              5V --| 5V        5 |-- GPIO5  -- A5 (MISO)
                             GND --| G         6 |-- GPIO6  -- MOSI
                             3V3 --| 3.3       7 |-- GPIO7  -- SS
              SCK -- A4 -- GPIO4 --| 4         8 |-- GPIO8  -- SDA   <== LED integrado (comparte pin con SDA)
                     A3 -- GPIO3 --| 3         9 |-- GPIO9  -- SCL
                     A2 -- GPIO2 --| 2        10 |-- GPIO10
           BOMBA ==> A1 -- GPIO1 --| 1        20 |-- GPIO20 -- RX
       SOLENOIDE ==> A0 -- GPIO0 --| 0        21 |-- GPIO21 -- TX
                                   +-------------+
```

Pines usados por el proyecto: GPIO0 = solenoide, GPIO1 = bomba, GPIO8 = LED integrado
(activo en bajo; comparte pin con SDA del bus I2C).


---

## Tabla de referencia de pines

| Lado izquierdo | Etiqueta en placa | Pin / GPIO | Etiqueta en placa | Lado derecho | Funciones / Buses |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **5V** (Alimentación) | `5V` | — | — | — | Entrada/salida de 5 V |
| **GND** (Tierra) | `G` | — | — | — | Tierra común |
| **3V3** (Alimentación) | `3.3` | — | — | — | Alimentación de 3.3 V |
| **SCK** / **A4** | `4` | `GPIO4` | — | — | SPI (`SCK`), ADC (`A4`) |
| **A3** | `3` | `GPIO3` | — | — | ADC (`A3`) |
| **A2** | `2` | `GPIO2` | — | — | ADC (`A2`) |
| **A1** | `1` | `GPIO1` | — | — | ADC (`A1`) |
| **A0** | `0` | `GPIO0` | — | — | ADC (`A0`) |
| — | — | `GPIO5` | `5` | **A5** / **MISO** | ADC (`A5`), SPI (`MISO`) |
| — | — | `GPIO6` | `6` | **MOSI** | SPI (`MOSI`) |
| — | — | `GPIO7` | `7` | **SS** | SPI (`SS`) |
| — | — | `GPIO8` | `8` | **SDA** | I2C (`SDA`) |
| — | — | `GPIO9` | `9` | **SCL** | I2C (`SCL`) |
| — | — | `GPIO10` | `10` | — | Pin digital / GPIO |
| — | — | `GPIO20` | `20` | **RX** | UART (`RX`) |
| — | — | `GPIO21` | `21` | **TX** | UART (`TX`) |

---

## Leyenda de categorías

* **Pin No.:** numeración de pines / GPIO
* **Power:** alimentación (`5V`, `3V3`)
* **ADC:** entradas analógicas (`A0`–`A5`)
* **SPI:** bus serie (`SCK`, `MISO`, `MOSI`, `SS`)
* **I2C:** bus serie en la placa (`SDA`, `SCL`)
* **GND:** tierra
* **UART:** comunicación serie (`RX`, `TX`)
* **Digital:** entradas/salidas digitales


## Alimentación en producción

Para grabar y probar se alimenta por el USB-C. En producción hay dos formas:

- **Recomendada:** 5 V al pin `5V` y GND al pin `G`. El regulador de 3,3 V de la placa alimenta
  el chip. Usar una fuente de 5 V estable de al menos 1 A: el Wi-Fi tiene picos de ~300 mA o más
  y el regulador de la placa suele ser de ~500 mA.
- **Alternativa:** 3,3 V regulados directo al pin `3.3` (más `G`). El chip admite 3,0 a 3,6 V.

Precauciones:

- **Nunca** conectar 5 V al pin `3.3`.
- No alimentar por los pines con el USB-C enchufado: en muchas versiones el pin `5V` está unido
  al VBUS del USB sin diodo y se puede devolver corriente al puerto de la PC. Si se necesitan
  ambos a la vez, poner un diodo Schottky en serie con la fuente de 5 V. Verificar el esquema de
  la versión de la placa.
- No alimentar la bomba ni el solenoide desde la placa: usar una fuente propia (5, 12 o 24 V
  según la carga) con un MOSFET o un módulo de relé, GND común y diodo de rueda libre en las
  cargas inductivas.
- Los GPIO son de 3,3 V y no toleran 5 V.
- Poner una resistencia pull-down de ~10 kohm en la entrada del MOSFET o relé de GPIO0
  (solenoide) y GPIO1 (bomba), para que no se activen durante el arranque o el reset (los pines
  flotan). GPIO0 y GPIO1 no son pines de strapping; GPIO2, GPIO8 y GPIO9 sí.


## Excitar cargas con GPIO0 y GPIO1

El firmware usa lógica activa en alto: GPIO en 1 = solenoide o bomba encendidos. Un GPIO no puede
manejar la carga directamente (entrega pocos mA a 3,3 V), así que se excita un transistor o un
relé. Siempre con fuente propia para la carga y GND común con la placa (`G`).

### Opción 1: MOSFET para cargas de continua (solenoide o bomba de 5 a 24 V)

Usar un MOSFET N de **nivel lógico** (se satura con 3,3 V en el gate), por ejemplo IRLZ44N o
IRLB8721. No sirven los IRF540 / IRFZ44N comunes.

```
                 +12 V (fuente propia de la carga)
                    |
          +---------+---------+
          |                   |
  [ SOLENOIDE / BOMBA ]       ^   D1 1N4007 (la flecha apunta a +12 V)
          |                   |
          +---------+---------+
                    |
                    | Drain
                 +--+
 GPIO0/1 -[220]--+ Gate    N-MOSFET de nivel logico (IRLZ44N)
             |   +--+
           [10k]    | Source
             |      |
 G (placa) --+------+----- GND comun (placa y fuente de la carga)
```

- `220` y `10k` son ohm: resistencia en serie en el gate y pull-down de gate a GND.
- D1 (diodo de rueda libre) va en paralelo con la carga, con la franja (cátodo) hacia +12 V.

### Opción 2: transistor NPN + relé (cargas de continua o de alterna)

Transistor NPN (2N2222 o BC337) que excita la bobina de un relé de 5 V (~70 a 100 mA).
La bobina se alimenta de la fuente de 5 V (no del pin `3.3`).

```
                          +5 V (fuente)
                             |
                   +---------+---------+
                   |                   |
             [ BOBINA RELE ]           ^   D1 1N4007 (la flecha apunta a +5 V)
                   |                   |
                   +---------+---------+
                             |
                             | Colector
                          +--+
GPIO0/1 -[1k]---+---------+ Base     NPN (2N2222 / BC337)
                |         +--+
              [10k]          | Emisor
                |            |
G (placa) ------+------------+----- GND comun
```

Contactos del relé (están aislados de la bobina y de la placa):

```
  fuente de la carga (+) ---- COM
                               NO ---- [ SOLENOIDE / BOMBA ] ---- fuente de la carga (-)
```

- `1k` y `10k` son ohm: resistencia de base y pull-down de base a GND.
- **BC547:** aguanta 100 mA continuos, así que solo sirve con relés de bobina chica (hasta
  ~50 a 60 mA); en ese caso bajar la resistencia de base a 470 a 680 ohm. Para relés comunes de
  70 a 100 mA (tipo SRD-05VDC) usar BC337 o 2N2222. El orden de las patas del BC547 varía según
  el fabricante: verificar en el datasheet antes de soldar.
- Usar `NO` (normalmente abierto): con el relé sin energizar, la carga queda apagada.
- Si se compra un **módulo de relé** (VCC a 5 V, GND a `G`, IN a GPIO0/1), ya trae transistor y
  diodo. Verificar que sea **activo en alto**: muchos son activo en bajo (IN en 0 enciende) y
  quedarían encendidos en reposo con este firmware.
- Si la carga es de red (220 V), usar un relé o módulo certificado para esa tensión, caja
  cerrada y fusible. No manipular el circuito con la red conectada.




## Endpoints

| Name                  | Endpoint                                 |
|-----------------------|------------------------------------------|
| Service Info          | http://[ESP32-IP]/                       |
| Irrigation Stated     | http://[ESP32-IP]/get_irrigation         |
| List of schedule task | http://[ESP32-IP]/get_scheduled          |

[OpenAPI Contract](./contract.yaml)