# H-Bridge proof of concept

minimale hard- & software + stappenplan dat aantoont dat 2 motoren onafhankelijk van elkaar kunnen draaien, en (traploos) regelbaar zijn in snelheid en draairichting.

### Hardware
* ESP32
* DRV8833 Dual H-Bridge Motor Driver (Texas Instruments), rode module met TB6612-pinout
  * datasheet: [drv8833.pdf](../../../datasheets/drv8833.pdf)
  * pinout van de module: [DRV8833_module_pinout.md](../../../datasheets/DRV8833_module_pinout.md)
* 2 x N20 motor 6V
* batterij 7,4V op de H-brug (motoren max 6V: in de software is 100% = 81% duty = 6V)

### Aansluitingen
| ESP32 / voeding | DRV8833 | motor |
|-----------------|---------|-------|
| GPIO 17 | AIN1 | rechts (uitgang A) |
| GPIO 18 | AIN2 | rechts (uitgang A) |
| GPIO 22 | BIN1 | links (uitgang B) |
| GPIO 21 | BIN2 | links (uitgang B) |
| 3,3 V van de ESP32 | STBY (= nSLEEP van de DRV8833) | - |
| GND van de ESP32 | GND | - |
| batterij 7,4 V | VM | - |
| 0 V batterij | GND | - |

Elke motor krijgt 2 PWM-signalen (20 kHz): PWM op IN1 = vooruit, PWM op IN2 = achteruit.

| xIN1 | xIN2 | werking |
|------|------|---------|
| 0 | 0 | vrijloop |
| PWM | 0 | vooruit |
| 0 | PWM | achteruit |
| 1 | 1 | remmen |

De module heeft geen PWMA/PWMB- en geen VCC-pin (NC): de snelheid wordt geregeld met PWM op de IN-pinnen en de DRV8833 maakt zijn logicaspanning zelf uit VM.

### Schema
![schema poc H-brug](schema_poc_hbridge.svg)

EasyEDA-schema van deze proof of concept: [schema_poc_hbridge.svg](schema_poc_hbridge.svg) (bron: [schema_poc_hbridge.json](schema_poc_hbridge.json), te openen in EasyEDA Standard). Volledig schema: [schema_linefollower_planB.svg](../../../technische%20tekeningen/elektronisch/schema_linefollower_planB.svg).

Zie [elektrisch_schema.pdf](../../../technische%20tekeningen/elektronisch/elektrisch_schema.pdf):
* pagina 2: batterij 7,4 V naar VM en GND van de H-brug
* pagina 4: ESP32 GPIO 17, 18, 22, 21 naar AIN1, AIN2, BIN1, BIN2; 3,3 V (VCC) en GND (GNDesp)
* pagina 5: H-brug -5U1 (DRV8833), STBY op 3,3 V
* pagina 7: motor M1 (rechterwiel) op AOUT1/AOUT2 = uitgang A, motor M2 (linkerwiel) op BOUT1/BOUT2 = uitgang B

### Code
H-brug_aansturing/H-brug_aansturing.ino (met SerialCommand.h en SerialCommand.cpp in dezelfde map)

### Stappenplan
1. Upload H-brug_aansturing.ino naar de ESP32.
2. Open de seriële monitor: 115200 baud, regeleinde "Both NL & CR".
3. Typ **links 50**: enkel de linkermotor draait vooruit, de rechtermotor staat stil.
4. Typ **rechts 50**: de rechtermotor draait ook vooruit (beide motoren onafhankelijk aangestuurd).
5. Typ **links 20**, **links 60**, **links 100**: de snelheid verandert traploos (elke waarde van 0 tot 100 kan).
6. Typ **links -50** en **rechts -50**: beide motoren draaien achteruit (draairichting).
7. Typ **stop**: beide motoren stoppen.
8. Optioneel: **test** laat beide motoren van 10% naar 100% oplopen in stappen van 10% (elk 1,5 s).

### Aandachtspunten
* 100% sturing = 6V op de motor (bij 7,4V batterij).
* Uitgang A van de driver zit aan het rechterwiel, uitgang B aan het linkerwiel.
* STBY moet hoog zijn (3,3 V): los of laag = de DRV8833 slaapt en de motoren draaien niet.
* VM max. 10,8 V (chip); 7,4 V (8,4 V vol geladen) valt daarbinnen. GND van batterij en ESP32 zijn verbonden.
