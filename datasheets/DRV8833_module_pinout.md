# DRV8833-module (breakoutbord)

Datasheet van de chip: [drv8833.pdf](drv8833.pdf) (Texas Instruments, "DRV8833 Dual H-Bridge Motor Driver").

| eigenschap | waarde |
|------------|--------|
| module | rood breakoutbord met DRV8833, pinout compatibel met de TB6612FNG (2 x 8 pinnen) |
| condensator op het bord | 10 µF tantaal (opdruk 106C) op VM |
| motorspanning VM | 2,7 tot 10,8 V (chip); in dit project 7,4 V (8,4 V vol geladen) |
| stroom | ca. 1,5 A RMS per brug (2 A piek) |
| logica-ingangen | 3,3 V en 5 V compatibel, PWM op de IN-pinnen |

### Pinout (opdruk onderkant)
| links | functie | rechts | functie |
|-------|---------|--------|---------|
| NC | niet aangesloten | VM | motorvoeding (batterij 7,4 V) |
| AIN2 | ingang brug A | NC | niet aangesloten (bij TB6612: VCC) |
| AIN1 | ingang brug A | GND | massa |
| STBY | nSLEEP van de DRV8833: hoog = actief | AO1 | uitgang A (motor rechts) |
| BIN1 | ingang brug B | AO2 | uitgang A (motor rechts) |
| BIN2 | ingang brug B | BO2 | uitgang B (motor links) |
| NC | niet aangesloten | BO1 | uitgang B (motor links) |
| GND | massa | GND | massa |

### Waarheidstabel per brug
| xIN1 | xIN2 | werking |
|------|------|---------|
| 0 | 0 | vrijloop |
| 1 / PWM | 0 | vooruit |
| 0 | 1 / PWM | achteruit |
| 1 | 1 | remmen |

### Verschillen met een TB6612FNG-module
* geen PWMA / PWMB: de snelheid wordt geregeld met PWM op AIN1/AIN2 en BIN1/BIN2
* geen VCC voor de logica: de DRV8833 maakt zijn logicaspanning zelf uit VM
* STBY is nSLEEP: intern naar laag getrokken, dus aansluiten op 3,3 V (zie het [elektrisch schema](../technische%20tekeningen/elektronisch/elektrisch_schema.pdf), pagina 5)
