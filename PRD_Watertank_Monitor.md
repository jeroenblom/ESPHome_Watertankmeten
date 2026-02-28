# PRD: Watertank Niveau Monitor voor Caravan
**Product Requirements Document**
**Versie:** 1.0
**Datum:** 2026-02-28
**Project:** ESPHome Watertank Meten

---

## 1. Projectoverzicht

### 1.1 Doelstelling
Real-time monitoring van het vulniveau van een watertank in een caravan via een ultrasone afstandssensor, weergegeven in Home Assistant als percentage, litervulling en visuele gauge.

### 1.2 Probleemstelling
Caravangebruikers weten niet hoeveel water er nog in de tank zit, wat leidt tot:
- Onverwacht tekort aan water tijdens gebruik
- Onnodig bijvullen van een al volle tank
- Geen historisch inzicht in waterverbruik

### 1.3 Oplossing
Een goedkope, draadloze sensor op basis van ESP32 + JSN-SR04T ultrasoon, aangestuurd via ESPHome, met integratie in Home Assistant voor dashboards en automatiseringen.

---

## 2. Hardware Specificaties

### 2.1 Componentenlijst

| Component | Model | Reden |
|---|---|---|
| Microcontroller | ESP32 DevKit v1 | Wi-Fi ingebouwd, ESPHome-ondersteuning, 3.3 V logica |
| Ultrasone sensor | JSN-SR04T (1.2 V → 5 V) | Waterdicht, geschikt voor natte omgeving, bereik 20–600 cm |
| Voeding | 5 V USB-adapter of 12 V → 5 V buck converter | Stabiele voeding vanuit caravanaccu |
| Behuizing | IP65 waterdichte doos | Bescherming van elektronica in vochtige omgeving |
| Kabels | Siliconen sensorkabel, min. 50 cm | Flexibel in koude omstandigheden |

### 2.2 Elektrisch Schema (Aansluitingen)

```
ESP32 DevKit          JSN-SR04T
─────────────         ──────────────
GPIO 5  ──────────── TRIG
GPIO 18 ──────────── ECHO  (via spanningsdeler: 1 kΩ + 2 kΩ → 3.3 V)
5 V     ──────────── VCC
GND     ──────────── GND
```

> **Belangrijk onderscheid voeding vs. GPIO-signalen:**
>
> - **Voeding (VIN / USB):** het ESP32 DevKit *board* accepteert 5 V via de
>   VIN-pin of micro-USB connector — een interne LDO regelt dit terug naar 3.3 V.
> - **GPIO-pinnen:** deze zijn **NIET 5 V-tolerant**. Volgens de Espressif
>   datasheet is de maximale GPIO-ingangsspanning VDD + 0.3 V ≈ **3.6 V**.
>   Het aansluiten van 5 V (ECHO-signaal van JSN-SR04T) direct op een GPIO
>   kan de chip beschadigen.
>
> **Oplossing:** gebruik een spanningsdeler (1 kΩ + 2 kΩ) of een dedicated
> 5 V → 3.3 V level shifter op de ECHO-lijn.

### 2.3 Tankdimensies (in te stellen per installatie)

| Parameter | Standaardwaarde | Omschrijving |
|---|---|---|
| `tank_hoogte_cm` | 60 | Totale hoogte van de tank in cm |
| `sensor_offset_cm` | 5 | Afstand van sensor tot max. waterniveau |
| `tank_diameter_cm` | 40 | Diameter (voor cilindrische tanks) |
| `tank_volume_liter` | 100 | Totaal volume in liters |
| `min_afstand_cm` | 3 | Minimale meetafstand sensor (dode zone) |

---

## 3. Software Architectuur

### 3.1 Technologie Stack

| Laag | Technologie |
|---|---|
| Firmware | ESPHome (YAML-configuratie) |
| Protocol | Wi-Fi (2.4 GHz) + MQTT / ESPHome native API |
| Platform | Home Assistant (HASS) |
| Dashboard | Lovelace (Gauge card, History graph, Entity card) |

### 3.2 ESPHome Sensor Pipeline

```
JSN-SR04T
   │  (ruwe afstand in cm, elke 2 s)
   ▼
ultrasonic_sensor (ESPHome component)
   │  filters: mediaan van 5 metingen, afkappen buiten bereik
   ▼
lambda (berekening)
   │  vulhoogte_cm = tank_hoogte_cm - sensor_offset_cm - afstand_cm
   │  percentage   = (vulhoogte_cm / nuttige_hoogte_cm) * 100
   │  liters       = percentage / 100 * tank_volume_liter
   ▼
Home Assistant sensors:
   ├── sensor.watertank_percentage   (0–100 %)
   ├── sensor.watertank_liters       (0–100 L)
   └── binary_sensor.watertank_laag  (< 20 %)
```

---

## 4. Functionele Eisen

### 4.1 Metingen

| ID | Eis | Prioriteit |
|---|---|---|
| F-01 | Het systeem meet de waterstand elke 30 seconden | Must |
| F-02 | Het systeem toont het vulniveau als percentage (0–100 %) | Must |
| F-03 | Het systeem toont het vulniveau in liters | Must |
| F-04 | Het systeem toont de ruwe afstand in cm (debug) | Should |
| F-05 | Meetwaarden worden gefilterd (mediaan 5 samples) om ruis te onderdrukken | Must |
| F-06 | Onrealistische waarden (buiten tankbereik) worden genegeerd | Must |

### 4.2 Meldingen & Automatiseringen

| ID | Eis | Prioriteit |
|---|---|---|
| F-07 | Home Assistant stuurt een melding bij vulniveau < 20 % (laag water) | Must |
| F-08 | Home Assistant stuurt een melding bij vulniveau > 95 % (tank bijna vol) | Should |
| F-09 | Dagelijks waterverbruik wordt bijgehouden (utility meter) | Should |
| F-10 | Historische grafiek van de afgelopen 7 dagen is beschikbaar | Should |

### 4.3 Connectiviteit

| ID | Eis | Prioriteit |
|---|---|---|
| F-11 | Het apparaat verbindt automatisch met het Wi-Fi netwerk van de caravan | Must |
| F-12 | Bij Wi-Fi-uitval slaat het apparaat de metingen lokaal op en synct bij herverbinding | Could |
| F-13 | OTA-updates (Over-The-Air firmware) zijn mogelijk via ESPHome dashboard | Must |
| F-14 | Het apparaat is bereikbaar via de ESPHome native API (geen MQTT vereist) | Must |

---

## 5. Niet-Functionele Eisen

| ID | Eis | Waarde |
|---|---|---|
| NF-01 | Nauwkeurigheid meting | ± 1 cm (≈ ± 1–2 % voor 60 cm tank) |
| NF-02 | Reactietijd dashboard update | < 5 seconden na meting |
| NF-03 | Stroomverbruik | < 200 mA @ 5 V (1 W) |
| NF-04 | Bedrijfstemperatuur | −10 °C tot +50 °C |
| NF-05 | Beschermingsklasse elektronica | IP65 (behuizing) |
| NF-06 | Opstarttijd na stroomuitval | < 30 seconden |
| NF-07 | Firmware stabiel (geen herstart nodig) | > 30 dagen uptime |

---

## 6. Home Assistant Dashboard

### 6.1 Lovelace Kaarten

```
┌─────────────────────────────────────────┐
│         WATERTANK CARAVAN               │
├──────────────┬──────────────────────────┤
│              │  Vulniveau               │
│   Gauge      │  [████████░░] 78 %       │
│   (0–100%)   │  78 liter / 100 liter    │
│              │                          │
├──────────────┴──────────────────────────┤
│  Historische grafiek (7 dagen)          │
│  ▂▃▅▇█▆▄▂  waterverbruik per dag       │
├─────────────────────────────────────────┤
│  Status:   Normaal                      │
│  Laatste meting: 14:32                  │
│  Sensor afstand: 13.4 cm               │
└─────────────────────────────────────────┘
```

### 6.2 Statusindicatoren

| Niveau | Status | Kleur | Actie |
|---|---|---|---|
| > 80 % | Vol | Groen | Geen |
| 20–80 % | Normaal | Blauw | Geen |
| < 20 % | Laag | Oranje | Pushmelding |
| < 5 % | Kritiek | Rood | Pushmelding + HA alarm |

---

## 7. ESPHome YAML Configuratie (Basis)

```yaml
esphome:
  name: watertank-caravan
  friendly_name: "Watertank Caravan"

esp32:
  board: esp32dev
  framework:
    type: arduino

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "Watertank Fallback"
    password: !secret ap_password

api:
  encryption:
    key: !secret api_key

ota:
  password: !secret ota_password

logger:

# Tankparameters (aanpassen aan eigen tank)
substitutions:
  tank_hoogte:     "60"   # cm totale tankdiepte
  sensor_offset:   "5"    # cm van sensor tot max. waterniveau
  tank_volume:     "100"  # liter totaal volume

sensor:
  # Ruwe ultrasone meting
  - platform: ultrasonic
    trigger_pin: GPIO5
    echo_pin: GPIO18
    name: "Watertank Afstand"
    id: watertank_afstand
    update_interval: 30s
    timeout: 2m
    filters:
      - median:
          window_size: 5
          send_every: 5
          send_first_at: 5
      - filter_out: nan
      - lambda: |-
          float max_afstand = ${tank_hoogte} - ${sensor_offset};
          if (x < 0.03 || x > max_afstand / 100.0) return {};
          return x;
    unit_of_measurement: "m"
    accuracy_decimals: 3

  # Berekend percentage
  - platform: template
    name: "Watertank Percentage"
    id: watertank_percentage
    unit_of_measurement: "%"
    icon: "mdi:water-percent"
    accuracy_decimals: 1
    update_interval: 30s
    lambda: |-
      float afstand_cm = id(watertank_afstand).state * 100.0;
      float nuttige_hoogte = ${tank_hoogte} - ${sensor_offset};
      float vulhoogte = nuttige_hoogte - afstand_cm;
      float pct = (vulhoogte / nuttige_hoogte) * 100.0;
      return clamp(pct, 0.0f, 100.0f);

  # Berekende liters
  - platform: template
    name: "Watertank Liters"
    id: watertank_liters
    unit_of_measurement: "L"
    icon: "mdi:water"
    accuracy_decimals: 1
    update_interval: 30s
    lambda: |-
      return id(watertank_percentage).state / 100.0 * ${tank_volume};

# Binaire sensor voor lage waterstand
binary_sensor:
  - platform: template
    name: "Watertank Laag"
    icon: "mdi:water-alert"
    lambda: |-
      return id(watertank_percentage).state < 20.0;
    device_class: problem
```

---

## 8. Installatie-instructies

### 8.1 Mechanische montage
1. Boor een gat van 22 mm in de tankdeksel (voor JSN-SR04T bevestiging)
2. Monteer de sensor met de bijgeleverde moer, dichting naar de tankzijde
3. Zorg dat de sensor loodrecht op het wateroppervlak staat (max. 3° afwijking)
4. Controleer dat er geen obstakels zijn tussen sensor en wateroppervlak

### 8.2 Elektrische installatie
1. Sluit JSN-SR04T aan op ESP32 (zie schema §2.2)
2. Gebruik een spanningsdeler op de ECHO-pin (1 kΩ + 2 kΩ)
3. Voed de ESP32 via de micro-USB poort (5 V uit caravanaccu via converter)
4. Monteer ESP32 in IP65 behuizing buiten de tank

### 8.3 Firmware installatie
1. Installeer ESPHome: `pip install esphome`
2. Kopieer `watertank-caravan.yaml` en stel `secrets.yaml` in
3. Flash via USB: `esphome run watertank-caravan.yaml`
4. Adopteer in Home Assistant via **Instellingen → ESPHome integratie**

### 8.4 Kalibratie
1. Vul tank volledig (100 %) en noteer de sensor-afstandswaarde → pas `sensor_offset` aan
2. Laat tank leeg lopen (0 %) en verifieer dat percentage 0 toont
3. Vul 50 liter en controleer of de liter-sensor ~50 L aangeeft

---

## 9. Risico's & Mitigaties

| Risico | Kans | Impact | Mitigatie |
|---|---|---|---|
| Valse echo's door tankwand | Middel | Hoog | Mediaanfilter + bereikafkapping |
| Condensvorming op sensor | Middel | Middel | Waterdichte JSN-SR04T variant |
| Wi-Fi bereik in caravan | Laag | Hoog | Fallback AP ingebouwd in ESPHome |
| Spanningsproblemen 5V/3.3V | Laag | Hoog | Spanningsdeler op ECHO-pin |
| Stroomuitval accu | Middel | Middel | Snelle herstart < 30 s |

---

## 10. Acceptatiecriteria

- [ ] Sensor meet stabiel zonder uitschieters bij stilstaand water
- [ ] Dashboard toont percentage, liters en status correct
- [ ] Pushmelding wordt verstuurd bij < 20 % vulling
- [ ] OTA-update werkt zonder USB-aansluiting
- [ ] Uptime > 7 dagen zonder handmatige herstart
- [ ] Meting wijkt max. ± 2 liter af van handmatig gemeten volume

---

## 11. Uitbreidingen (Backlog)

| Prioriteit | Feature |
|---|---|
| Could | Temperatuurmeting buitenomgeving (DS18B20) |
| Could | Energiemeting ESP32 stroomverbruik |
| Won't | Kleurenscherm op de tank zelf |
| Could | MQTT-ondersteuning naast native API |
| Should | Utility meter voor dagelijks waterverbruik |

---

*Dit PRD is een levend document en wordt bijgewerkt naarmate het project vordert.*
