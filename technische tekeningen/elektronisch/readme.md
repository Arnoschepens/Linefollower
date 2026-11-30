# Elektronische tekeningen

## Elektrisch schema (plan B)
[elektrisch_schema.pdf](elektrisch_schema.pdf): volledig schema getekend in EPLAN (7 pagina's).

| pagina | inhoud |
|-------:|--------|
| 1 | titelblad |
| 2 | voeding: batterij 7,4 V naar de converter (C7,4V / 0V) en naar de H-brug (VM / GND) |
| 3 | converter -3U1: 7,4 V naar 5 V (C5V / C0V) |
| 4 | ESP32 -4U1: VIN via schakelaar S1 (toevoer), start/stop-knop S2 op GPIO 23, LED P1 met R1 220 Ω op GPIO 27, sensoren D2 tot D7, H-brug AIN1/AIN2/BIN1/BIN2 |
| 5 | H-brug -5U1: DRV8833 Dual H-Bridge Motor Driver (STBY op 3,3 V) |
| 6 | IR-sensormodule -6U1: D2 tot D7 aangesloten, VCC en IR op 3,3 V |
| 7 | motoren: M1 op uitgang A (rechterwiel), M2 op uitgang B (linkerwiel) |

## Deelschema's (EasyEDA) per proof of concept
| proof of concept | svg | json |
|---|---|---|
| H-brug | [schema_poc_hbridge.svg](../../code/proof%20of%20concepts/hbridge/schema_poc_hbridge.svg) | [json](../../code/proof%20of%20concepts/hbridge/schema_poc_hbridge.json) |
| sensor | [schema_poc_sensor.svg](../../code/proof%20of%20concepts/sensor/schema_poc_sensor.svg) | [json](../../code/proof%20of%20concepts/sensor/schema_poc_sensor.json) |
| interrupt | [schema_poc_interrupt.svg](../../code/proof%20of%20concepts/interrupt/schema_poc_interrupt.svg) | [json](../../code/proof%20of%20concepts/interrupt/schema_poc_interrupt.json) |

## Schema per proof of concept
| proof of concept | pagina's |
|------------------|----------|
| [H-brug](../../code/proof%20of%20concepts/hbridge/readme.md) | 2, 4, 5 en 7 |
| [sensor](../../code/proof%20of%20concepts/sensor/readme.md) | 4 en 6 |
| [interrupt](../../code/proof%20of%20concepts/interrupt/readme.md) | 4 |

## EasyEDA-schema
![schema linefollower plan B](schema_linefollower_planB.svg)

[schema_linefollower_planB.svg](schema_linefollower_planB.svg): export uit EasyEDA.
[easyeda_linefollower_planB.json](easyeda_linefollower_planB.json): hetzelfde schema in EasyEDA (Standard), met dezelfde namen als in het EPLAN-schema.
Openen: EasyEDA Standard -> File -> Open -> EasyEDA Source (of File -> File Source en de inhoud plakken).

| onderdeel | EasyEDA | EPLAN |
|-----------|---------|-------|
| batterij 7,4 V | B1 | pagina 2 |
| converter 7,4 V naar 5 V | U1 | -3U1 |
| schakelaar toevoer | S1 | -4S1 |
| ESP32 | U2 | -4U1 |
| drukknop START | S2 | -4S2 |
| weerstand 220 Ω | R1 | -R1 |
| LED controlelamp | P1 | -4P1 |
| DRV8833-module | U3 | -5U1 |
| motor A (rechts) | M1 | -7M1 |
| motor B (links) | M2 | -7M2 |
| IR-sensormodule | U4 | -6U1 |

Netten: VBAT, GND, C5V, VIN, 3V3, START, LED, LED_A, AIN1, AIN2, BIN1, BIN2, D2 tot D7, AO1, AO2, BO1, BO2.
