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

### Diagrama de la fuente de alimentación

Transformador, puente de diodos, filtros y regulador de 5 V.

#### Etapa 1: entrada de 220 V, transformador y rectificación

```
 L o--[ F1 ]--+---------+---------+          +------------------+
              |         |         +----------| 220 V      9 V AC|----o AC1
            [RV1]     [ CX ]                 |  T1 (10 VA)      |
              |         |         +----------| aislado          |----o AC2
 N o----------+---------+---------+          +------------------+


            AC1 o----[ ~       + ]----o +VDC  (~11 a 13 V sin regular)
                     [  BR1      ]
            AC2 o----[ ~       - ]----o GND
```

#### Etapa 2: filtrado y regulación a 5 V

```
                                    D2 1N4007
                                +------|<------+
                                |              |
 +VDC o--+-------+-------+------+--[ 7805 ]----+--[ FB1 ]--+-------+----o 5V
         |       |       |      |  IN     OUT  |           |       |
         |     [ C1 ]  [ C2 ] [ C3 ]  GND    [ C4 ]      [ C5 ]  [ C6 ]
         |       |       |      |      |       |           |       |
 GND o-----------+-------+------+------+-------+-----------+-------+----o G
```

#### Componentes

- `F1`: fusible lento de 160 mA. `RV1`: varistor para 275 V AC (14D431K). `CX`: 100 nF clase X2
  (film de polipropileno, para 275 V AC; no usar cerámico ni electrolítico).
- `T1`: transformador 220 V a 9 V AC, de 10 VA. Alimenta la placa (picos de ~350 mA) y las dos
  bobinas de los relés (~240 mA): unos 600 mA en el peor caso.
- `BR1`: puente de diodos de 4 A o más (KBU4J).
- Electrolíticos (con polaridad, la franja es el negativo): `C1` 4700 uF / 35 V y `C5`
  1000 uF / 16 V.
- Cerámicos (sin polaridad, X7R de 50 V): `C2` 100 nF; `C3` 330 nF y `C4` 100 nF, pegados al
  7805; `C6` 100 nF, junto a la placa.
- `7805`: LM7805 en TO-220 **con disipador** (disipa de 2 a 4 W).
- `D2`: protege el regulador de la descarga de `C5` al apagar.
- `FB1`: perla de ferrita o inductor de 10 uH (1 A o más).

#### Notas

- La bomba y el solenoide son de alterna y no se alimentan de esta fuente: se conmutan con
  los contactos del relé (Opción 2; la bomba, a través de un contactor) y **no llevan diodo en
  paralelo**.
- Para que el 7805 caliente menos, se puede reemplazar por un módulo step-down (LM2596)
  ajustado a 5,0 V con multímetro antes de conectar la placa.
- Alejar los cables de la bomba de la placa.
- La etapa de 220 V puede causar electrocución o incendio: caja cerrada y aislada (con tierra
  si es metálica), y que la arme o revise un electricista. Alternativa más segura: una fuente
  comercial certificada en lugar de la etapa 1.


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

Transistor NPN (2N2222 o BC337) que excita la bobina de un relé de 5 V (~120 mA).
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
GPIO0/1 -[560]--+---------+ Base     NPN (2N2222 / BC337)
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

- `560` y `10k` son ohm: resistencia de base y pull-down de base a GND.
- **Relé usado: SRA-05VDC-CL (5 pines):** bobina de 5 V, 42 ohm, ~120 mA (0,6 W). Contactos
  `COM`, `NO` y `NC`; 10 A, hasta 125 V AC según los distribuidores. Verificar en el datasheet.
- **No conectar 220 V a sus contactos.** Solo conmuta 24 V AC: el solenoide (GPIO0) y la bobina
  de 24 V AC del contactor de la bomba (GPIO1). El contactor conmuta los 220 V.
- Transistor: BC337 o 2N2222. El BC547 (100 mA máx.) **no sirve** para este relé.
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