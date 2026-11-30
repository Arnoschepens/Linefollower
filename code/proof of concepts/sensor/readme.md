# Sensoren proof of concept

minimale hard- en software die aantoont dat minimaal 6 sensoren onafhankelijk van elkaar kunnen uitgelezen worden (geen calibratie, normalisatie of interpolatie). Hierbij moet een zo groot mogelijk bereik van de AD converter benut worden (indien van toepassing)

### Hardware
* ESP32
* 8-kanaals IR tracking sensor module (kanalen D2 tot D7 gebruikt, D1 en D8 niet aangesloten)

### Aansluitingen (links -> rechts)
| pin module | sensor in de code | ESP32 |
|------------|-------------------|-------|
| VCC | - | 3,3 V |
| IR | - | 3,3 V (samen met VCC: IR-leds altijd aan) |
| D1 | - | niet aangesloten |
| D2 | S1 | GPIO 36 |
| D3 | S2 | GPIO 39 |
| D4 | S3 | GPIO 34 |
| D5 | S4 | GPIO 35 |
| D6 | S5 | GPIO 32 |
| D7 | S6 | GPIO 33 |
| D8 | - | niet aangesloten |
| GND | - | GND |

Alle 6 pinnen zitten op ADC1, zodat ze ook werken terwijl Bluetooth/WiFi actief is.

### Schema
![schema poc sensor](schema_poc_sensor.svg)

EasyEDA-schema van deze proof of concept: [schema_poc_sensor.svg](schema_poc_sensor.svg) (bron: [schema_poc_sensor.json](schema_poc_sensor.json), te openen in EasyEDA Standard). Volledig schema: [schema_linefollower_planB.svg](../../../technische%20tekeningen/elektronisch/schema_linefollower_planB.svg).

Zie [elektrisch_schema.pdf](../../../technische%20tekeningen/elektronisch/elektrisch_schema.pdf):
* pagina 4: ESP32 GPIO 36, 39, 34, 35, 32, 33 naar D2 tot D7; 3,3 V (VCC) en GND (GNDesp)
* pagina 6: sensormodule -6U1, VCC en IR samen op 3,3 V, D1 en D8 niet aangesloten

### Code
ESP32_sensoren_kalibratie.ino

### Bereik van de AD converter
* resolutie 12 bit: analogReadResolution(12) geeft 0 - 4095
* demping 11 dB per pin: analogSetPinAttenuation(pin, ADC_11db) zodat het volledige ingangsbereik gebruikt wordt
* elke waarde is het gemiddelde van 8 metingen (minder ruis)

### Stappenplan
1. Upload ESP32_sensoren_kalibratie.ino naar de ESP32.
2. Open de seriële monitor: 115200 baud.
3. Zonder kalibratie toont de monitor elke 300 ms de ruwe waarde van elke sensor (S1 tot S6).
4. Beweeg een zwarte lijn onder de sensoren: enkel de waarde van de sensor boven de lijn verandert, de andere blijven gelijk (onafhankelijk uitgelezen).

### Opmerking
De sketch heeft ook een optionele kalibratie (w = wit, b = zwart, r = reset, s = toon). Voor deze proof of concept zijn enkel de ruwe waarden nodig: stuur r om terug ruwe waarden te tonen.
