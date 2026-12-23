# Anker SOLIX Solarbank – Zero-Feed-In Controller (Blueprint)

> **Version 3.10.1** · Blueprint für Home Assistant
> Proportionalregler (P-Regler) mit Feed-Forward, adaptivem Kp,
> Median-Filter, SOC-Schutz, Nur-Laden-Modus (Winter) und
> Dashboard-Schaltern.

Dieser Blueprint regelt eine **Anker SOLIX Solarbank AC** so, dass das
Haus möglichst **null Netz-Bezug/-Einspeisung** hat:

- **PV-Überschuss** → Akku laden (exakt auf die Überschussmenge geregelt)
- **Hauslast > PV** → Akku entladen (deckt die Differenz)
- **Akku voll/leer** → STANDBY, Schutz über SOC-Grenzen
- **Schnelle Wolken-Reaktion** über PV-Feed-Forward und adaptiven Kp
- **Winter-Modus**: Überschuss laden, Entladung komplett gesperrt
- **Bekannte Verbraucher** (eigene Watt-Sensoren) aus der Regelung herausrechnen

Kein Pendeln, kein Sägezahn: weiche proportionale Korrektur im 2s-Zyklus
statt harter Leistungssprünge — die Anker-Reaktionszeit (~8s) wird
respektiert, ein Overshoot-Cap verhindert jede Überkompensation.

---

## Inhaltsverzeichnis

1. [Voraussetzungen](#voraussetzungen)
2. [Benötigte Entitäten der Solarbank](#benötigte-entitäten-der-solarbank)
3. [Benötigte Helper](#benötigte-helper)
4. [Grid-Historie (Median-Filter)](#grid-historie-median-filter)
5. [Installation](#installation)
6. [Konfiguration (alle Parameter)](#konfiguration-alle-parameter)
7. [So funktioniert die Regelung](#so-funktioniert-die-regelung)
8. [Betriebsarten](#betriebsarten)
9. [Debug-Ausgaben](#debug-ausgaben)
10. [Grenzen & Hinweise](#grenzen--hinweise)

---

## Voraussetzungen

- Home Assistant mit Blueprint-Support (getestet mit HA 2026.x)
- Eine Integration, die die Solarbank als Entitäten bereitstellt
  (z. B. Modbus-basiert). Benötigt werden die unten aufgeführten
  Entitäts-Typen.
- Sensoren:
  - **Netzzähler**: Leistung in Watt, **Bezug positiv / Einspeisung
    negativ** (Vorzeichenkonvention zwingend!)
  - **PV-Gesamtleistung** in Watt (für den Feed-Forward)
  - optional: Watt-Sensoren bekannter Verbraucher (Fußbodenheizung,
    IT-Last, Wärmepumpe, …)

## Benötigte Entitäten der Solarbank

| Entität | Typ | Zweck |
|---|---|---|
| Leistungsfluss | `select` | Lade-/Entlademodus. Muss die Optionen **`charge`** und **`discharge`** (kleingeschrieben) besitzen |
| Leistungssteuerung | `number` | Setzt Lade-/Entladeleistung in Watt (0 = aus) |
| Batterie SOC | `sensor` (battery) | Ladezustand in Prozent |
| Ladeobergrenze (SOC Max) | `number` | Maximale Ladegrenze, wird vom Blueprint ausgelesen |
| Entladegrenze (SOC Min) | `number` | Minimale Entladegrenze, wird vom Blueprint ausgelesen |

> Die SOC-Grenzen werden automatisch aus der Solarbank gelesen und
> können im Blueprint optional überschrieben werden („Override").

## Benötigte Helper

Vier Helper, einmalig anlegen (UI: *Einstellungen → Geräte & Dienste →
Helfer*) oder per YAML:

```yaml
input_select:
  anker_solix_controller_state:
    name: Anker Solix Controller Zustand
    options:
      - CHARGE
      - DISCHARGE
      - STANDBY
    icon: mdi:battery-sync

input_datetime:
  anker_solix_state_since:
    name: Anker Solix Zustand seit
    has_date: true
    has_time: true

input_boolean:
  anker_solix_charge_only:
    name: Anker Solix Nur-Laden (Winter)
    icon: mdi:snowflake
  anker_solix_debug:
    name: Anker Solix Debug
    icon: mdi:bug-outline
```

| Helper | Typ | Zweck |
|---|---|---|
| `input_select.*_controller_state` | input_select | Interner Zustand des Reglers (**genau die 3 Optionen**, keine weiteren) |
| `input_datetime.*_state_since` | input_datetime | Zeitstempel des letzten Zustandswechsels (für Umschalt-Hysteresen) |
| `input_boolean.*_charge_only` | input_boolean | **Nur-Laden-Modus (Winter)**: EIN = Entladung komplett gesperrt, Laden nur bei echtem PV-Überschuss |
| `input_boolean.*_debug` | input_boolean | **Debug-Logging**: vom Dashboard schaltbar, wirkt innerhalb eines 2s-Zyklus |

Die beiden `input_boolean`-Helper lohnen sich als Karten im Dashboard —
damit steuerst du Winter-Modus und Debug ohne Automatisierungs-Editor.

## Grid-Historie (Median-Filter)

Manche Zähler (Modbus/Eastron u. a.) liefern sporadische Fehlwerte —
z. B. exakt `7885 W` für genau einen Tick. Ein solcher Ausreißer würde
den Regler kurzzeitig in einen falschen Zustand reißen. Der Blueprint
bildet deshalb den **Median der letzten Grid-Werte** und regelt auf den
geglätteten Wert.

Dafür wird ein Template-Sensor benötigt, der die letzten Werte als
kommagetrennte Liste vorhält (`configuration.yaml`):

```yaml
template:
  - sensor:
      - name: "Grid Historie"
        unique_id: grid_history_median
        state: >
          {% set raw = states('sensor.<DEIN_NETZZAEHLER>') | float(0) %}
          {% set hist = this.state | default('') %}
          {% if hist in ['', 'unknown', 'unavailable'] %}
            {% set vals = [] %}
          {% else %}
            {% set vals = hist.split(',') | map('float', 0) | list %}
          {% endif %}
          {% set vals = (vals + [raw])[-5:] %}
          {{ vals | join(',') }}
```

Der Sensor hängt jeden neuen Zählerwert an und kürzt auf die letzten 5
(über `this.state` speichert er seinen eigenen Stand — die „Historie",
die HA-Templates sonst nicht bieten). Der Blueprint bildet daraus den
Median und verarbeitet 1–5 Werte korrekt.

> Wer den Median bereits **sensorseitig** filtert (z. B. ESPHome:
> `filters: [- median: {window_size: 3}]`), kann den Blueprint-Median
> über den Schalter „Median-Filter aktiv" deaktivieren.

## Installation

1. Blueprint importieren:
   - entweder in HA: *Einstellungen → Automatisierungen → Blueprint
     importieren* (URL bzw. Pfad dieser YAML-Datei),
   - oder die Datei `anker_solix_zero_feedin_controller.yaml` nach
     `<config>/blueprints/automation/<beliebiger-ordner>/` kopieren.
2. Helper anlegen (siehe oben), HA-Konfiguration neu laden.
3. Grid-Historie-Template-Sensor anlegen (falls Median aktiv).
4. Neue **Automatisierung aus Blueprint** erstellen und alle
   Pflicht-Felder belegen: Zähler, Solarbank-Entitäten, PV-Sensor,
   Helper und die beiden input_boolean-Helper.
5. Automatisierung aktivieren — der Regler startet automatisch
   (Initialisierung erkennt den aktuellen Anker-Modus).

## Konfiguration (alle Parameter)

### Messwerte & Schalter

| Parameter | Default | Beschreibung |
|---|---|---|
| `grid_sensor` | – | Netzleistung: Bezug (+) / Einspeisung (−) |
| `grid_history_sensor` | – | Template-Sensor mit den letzten Grid-Werten (Median, siehe oben) |
| `median_filter` | EIN | EIN: Median nutzen (glättet, filtert Ausreißer). AUS: Rohwert (sofortige Reaktion) |
| `pv_power_sensor` | – | PV-Gesamtleistung in Watt — aktiviert den Feed-Forward |
| `pv_feedforward` | EIN | Feed-Forward an/aus (AUS = nur Grid-Rückkopplung) |
| `device_power_sensors` | leer | Bekannte Verbraucher: beliebig viele Power-Sensoren (W) |
| `device_compensation` | AUS | EIN: Summe der bekannten Verbraucher wird von der Netzleistung abgezogen — der Regler regelt nur den Rest-Verbrauch; die Geräte laufen bewusst übers Netz |
| `helper_debug` | – | input_boolean: Debug-Logging vom Dashboard schalten |
| `charge_only_toggle` | – | input_boolean: Nur-Laden-Modus (Winter) vom Dashboard schalten |

### Solarbank-Entitäten & Helper

| Parameter | Beschreibung |
|---|---|
| `power_mode` | Select „Leistungsfluss" (Optionen `charge`/`discharge`) |
| `power_limit` | Number „Leistungssteuerung" (Watt) |
| `soc_sensor` | Sensor Batterie-SOC (%) |
| `max_soc_entity` / `min_soc_entity` | Number-Entitäten Ladeobergrenze/Entladegrenze |
| `override_max_soc` / `override_min_soc` | 0 = Anker-Werte nutzen; >0 = eigener Wert erzwingt |
| `helper_state` / `helper_since` | input_select / input_datetime (siehe Helper) |

### Regelung

| Parameter | Default | Beschreibung |
|---|---|---|
| `target_charge` | −20 W | Ziel-Netzleistung beim Laden (leichter Überschuss erlaubt) |
| `target_discharge` | +20 W | Ziel-Netzleistung beim Entladen |
| `deadband` | 20 W | Totzone um den Zielwert — kein Nachregeln bei Rauschen |
| `kp` | 0.4 | Basis-Proportionalbeiwert (0.3–0.5 empfohlen wegen Anker-Reaktionszeit) |
| `max_step` | 200 W | Maximale Leistungsänderung pro 2s-Zyklus (= 100 W/s) |
| `max_power` | 1500 W | Absolute Obergrenze Lade-/Entladeleistung |
| `min_charge_power` | 100 W | Kleinste Ladeleistung (Firmware < 1.4.1: 100 W Minimum). Im Winter-Modus wird stattdessen 0 W als Floor genutzt |
| `min_discharge_power` | 10 W | Kleinste Entladeleistung (ab Firmware 1.4.1 sind 1 W möglich) |
| `switch_delay_charge_to_discharge` | 30 s | Anhaltender Bezug am Lade-Minimum, bevor auf Entladen umgeschaltet wird |
| `switch_delay_discharge_to_charge` | 30 s | Anhaltende Einspeisung am Entlade-Minimum, bevor auf Laden umgeschaltet wird |

## So funktioniert die Regelung

### P-Regler mit Feed-Forward (2s-Zyklus)

```
new_power = power + clamp(Kp_adaptiv × error, ±max_step) ± delta_pv
```

- **error** = Zielwert − Regelwert (Laden) bzw. Regelwert − Zielwert (Entladen)
- **Regelwert** = gemessene Netzleistung − bekannte Verbraucher (falls aktiv)
- **delta_pv** = PV-Sprung aus dem State-Trigger (`to_state − from_state`):
  Ein Wolken-Event wird **sofort voll** übernommen — nicht von max_step
  gekappt (sonst wirkungslos), aber vom Overshoot-Cap begrenzt
- **Overshoot-Cap**: Es wird nie mehr geladen/entladen, als der messbare
  Überschuss/Bezug zulässt — ein Sensor-Spike kann keinen Unsinnswert befehlen
- **Adaptiver Kp** (Gain-Scheduling):

| \|error\| | Kp | Verhalten |
|---|---|---|
| > 300 W | 1.0 | volle Sofort-Korrektur (Cap schützt) |
| 80–300 W | 0.6 | zügige Annäherung |
| < 80 W | `kp` | Feinregelung |

### Zustandsmaschine (3 Zustände)

```mermaid
stateDiagram-v2
    [*] --> STANDBY
    STANDBY --> CHARGE: Überschuss >= min_charge + Totzone
    CHARGE --> STANDBY: SOC >= Max
    STANDBY --> DISCHARGE: Bezug > Ziel + Totzone (SOC > Min)
    DISCHARGE --> CHARGE: Einspeisung am Minimum (SOC < Max)
    CHARGE --> DISCHARGE: Bezug am Minimum, Hysterese abgelaufen
    DISCHARGE --> STANDBY: SOC <= Min / Winter-Modus AN
```

- **Handshakes:** Moduswechsel erst, wenn der aktuelle Modus an seinem
  Leistungsminimum klebt UND die Verzögerungszeit abgelaufen ist —
  kurzfristige Bezugsspitzen regelt der P-Regler selbst weg.
- **SOC-Gates:** SOC ≥ max_soc → STANDBY (voll); SOC ≤ min_soc →
  Leistung 0 + Lademodus + STANDBY (leer). Greifen immer, auch
  mitten im Betrieb.

## Betriebsarten

### Standard (beide Helper AUS)

Null-Feed-In in beide Richtungen: Überschuss laden, Bezug entladen,
bis die SOC-Grenzen erreicht sind.

### Nur-Laden-Modus / Winter (`charge_only` EIN)

- **Entladung komplett gesperrt** — auch mitten im Entladen stoppt sie
  innerhalb eines 2s-Zyklus (Leistung → 0, Anker in den Lademodus,
  Zustand → STANDBY). Das Haus läuft übers Netz.
- **Laden nur bei echtem PV-Überschuss** (Floor 0 W statt
  min_charge_power — kein Netzstrom in den Akku).
- Akku voll → ruht. Kein Zyklusverschleiß, keine schleichende
  Tiefentladung im Winter.
- Idealerweise saisonal schalten (z. B. November → EIN, März → AUS),
  auch per eigener Kalender-Automatisierung möglich.

### Bekannte Verbraucher herausrechnen (`device_compensation` EIN)

```
Regelwert = gemessene Netzleistung − Σ(Geräte-Sensoren)
```

Beispiel: Zähler meldet 800 W, die Fußbodenheizung meldet 200 W →
geregelt wird auf 600 W. Die Batterie reagiert **nicht** auf das
Zu-/Abschalten bekannter Geräte — diese laufen bewusst übers Netz, der
Akku wird geschont. Wirkt auf Fehler, Overshoot-Caps, Moduswechsel und
STANDBY-Logik: Geräte-Schalten löst also auch **keinen** Moduswechsel
aus.

**Fail-safe:** Sensoren, die `unavailable` sind oder älter als 120 s,
zählen als 0 W — der Regler fällt automatisch auf normales Verhalten
zurück.

## Debug-Ausgaben

Mit aktivem Debug-Helper (`input_boolean.*_debug` EIN) erscheint im
Logbuch alle 2s eine Statuszeile:

```
SOLIX Controller Grid=250W (raw=260.7W) | Geraete=200W | Regelwert=50W | Mode=charge | Power=100W | SOC=70% (10-97%) | Error=-55W | Kp=0.6 | PV=900W | dPV=0W | Winter=aus | Zustand=CHARGE
```

Dazu Zustandswechsel- und Korrektur-Meldungen (`CHARGE 400W → 520W …`,
`WINTER: Entladung gesperrt -> STANDBY …`, `SOC GATE: …`). Das
Logbuch liefert damit eine vollständige Regelhistorie.

## Grenzen & Hinweise

- **Anker-Reaktionszeit ~8s:** Der Regler arbeitet mit 2s-Zyklus und
  begrenzter Schrittweite, damit die Solarbank jedem Befehl folgen
  kann. Unter 8s Reaktion ist physikalisch nicht drin.
- **Vorzeichenkonvention des Zählers** ist die häufigste
  Fehlkonfiguration: Bezug = positiv, Einspeisung = negativ.
- **Firmware:** Ladeleistungen unter 100 W erfordern Anker-Firmware
  ≥ 1.4.1 (Entladen ab 1 W). Ältere Firmware: `min_charge_power` = 100.
- **Median-Trägheit:** Der Median glättet ~5–10s. Bei schnellen
  Lastwechseln ist das gewollt (kein Pendeln); der Feed-Forward
  kompensiert PV-Seite sofort.
- Der Blueprint schreibt ausschließlich auf die konfigurierten
  Solarbank-Entitäten und Helper — keine weiteren Seiteneffekte.

---

*Blueprint: `anker_solix_zero_feedin_controller.yaml` · Getestet mit
Anker SOLIX Solarbank Max AC · Haftung ausgeschlossen.*
