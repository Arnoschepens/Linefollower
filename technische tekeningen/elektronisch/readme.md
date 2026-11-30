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

## Schema per proof of concept
| proof of concept | pagina's |
|------------------|----------|
| [H-brug](../../code/proof%20of%20concepts/hbridge/readme.md) | 2, 4, 5 en 7 |
| [sensor](../../code/proof%20of%20concepts/sensor/readme.md) | 4 en 6 |
| [interrupt](../../code/proof%20of%20concepts/interrupt/readme.md) | 4 |

## Overige bestanden
* easyeda_linefollower_planB.json: EasyEDA-project
