---
''
HINWEIS: KEINE HAFTUNG, KEINE GARANTIE DAS ES FUNKTIONIERT!
Ich kann weder Programmieren, noch weiß ich, was ich tu!
Ich hab keine Ahnung von GIT und alles drumherum - es ist ein experiement!
Evtl. kann ich ISSUES bearbeiten, evtl auch nicht!
''
--- 


# Anker-Solix-AC---Power-Flow-Controller

Der Controller regelt die Lade- und Entladeleistung dynamisch, um den Netzbezug bzw. die Netzeinspeisung möglichst nahe am Zielwert zu halten.     Eine Zustandsmaschine mit Leistungsrampen und Umschaltverzögerungen     verhindert unnötiges Pendeln zwischen Laden und Entladen und sorgt für ein stabiles und schonendes Regelverhalten.

# Anker - Power Flow Controller

**Version 2.4.1**

Intelligenter Zero-Feed-In-Controller für die Anker SOLIX Solarbank AC.

Der Controller regelt die Lade- und Entladeleistung dynamisch, um den Netzbezug bzw. die Netzeinspeisung möglichst nahe am Zielwert zu halten. Eine Zustandsmaschine mit Leistungsrampen und Umschaltverzögerungen verhindert unnötiges Pendeln zwischen Laden und Entladen.

## Voraussetzungen

### Entities der Solarbank

| Entity | Typ | Beschreibung |
|--------|-----|--------------|
| `sensor.*_soc` | sensor | Batterie-Ladezustand |
| `select.*_leistungsfluss` | select | Lade-/Entlademodus (charge/discharge) |
| `number.*_netzleistung` | number | Lade-/Entladeleistung |

### Benötigte Helper

| Helper | Typ | Zweck |
|--------|-----|-------|
| `input_select.solix_controller_state` | input_select | Interner Zustand (6 Optionen) |
| `input_datetime.solix_state_since` | input_datetime | Zeitstempel des letzten Zustandswechsels |
| `input_boolean.solix_debug` | input_boolean | Debug-Ausgaben ein/aus |

**input_select.solix_controller_state** muss folgende Optionen enthalten:
```
CHARGE, REDUCE_CHARGE, WAIT_DISCHARGE,
DISCHARGE, REDUCE_DISCHARGE, WAIT_CHARGE
```

## Konfiguration

### Zielwerte

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `target_charge` | -20 W | Gewünschte Netzleistung beim Laden (leichte Einspeisung verhindert Pendeln) |
| `target_discharge` | +20 W | Gewünschte Netzleistung beim Entladen (leichter Bezug verhindert versehentliche Einspeisung) |

### Umschalten

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `switch_threshold` | 300 W | Netzleistung, ab der ein Richtungswechsel vorbereitet wird |
| `switch_delay` | 20 s | Wartezeit vor dem Umschalten (verhindert Flattern) |

### Leistung

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `min_power` | 100 W | Kleinste zulässige Leistung + Startwert nach Wechsel |
| `max_power` | 1500 W | Maximale Lade- / Entladeleistung |

### Regelung

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `deadband` | 20 W | Totzone um den Zielwert (keine Änderung) |
| `max_step` | 400 W | Größte Leistungsänderung pro Regelvorgang |

## Zustandsmaschine

```mermaid
stateDiagram-v2
    [*] --> CHARGE: Init (Select=charge)
    [*] --> DISCHARGE: Init (Select=discharge)

    CHARGE --> REDUCE_CHARGE: Grid > switch_threshold
    REDUCE_CHARGE --> WAIT_DISCHARGE: Power ≤ min_power
    WAIT_DISCHARGE --> DISCHARGE: Grid > threshold (nach Delay)
    WAIT_DISCHARGE --> CHARGE: Grid ≤ threshold

    DISCHARGE --> REDUCE_DISCHARGE: Grid < -switch_threshold
    REDUCE_DISCHARGE --> WAIT_CHARGE: Power ≤ min_power
    WAIT_CHARGE --> CHARGE: Grid < -threshold (nach Delay)
    WAIT_CHARGE --> DISCHARGE: Grid ≥ -threshold
```

## Detaillogik pro Zustand

### STATE: CHARGE

Lädt die Batterie und regelt die Leistung dynamisch.

```mermaid
flowchart TD
    A[STATE_CHARGE] --> B{Grid > switch_threshold?}
    B -->|Ja| C[→ REDUCE_CHARGE]
    B -->|Nein| D{Im Deadband?}
    D -->|Ja| E[Stop - alles OK]
    D -->|Nein| F[Berechne Error]
    F --> G[error = target_charge - grid]
    G --> H[Step aus Error-Bereich]
    H --> I[new_power = power ± step]
    I --> J{new_power ≠ power?}
    J -->|Ja| K[Leistung schreiben]
    J -->|Nein| L[Stop - unverändert]
```

**Error-Formel:** `error = target_charge - grid`
- Grid = -700W (Einspeisung): error = +680 → power **erhöhen** (mehr Solar absorbieren)
- Grid = +50W (Bezug): error = -70 → power **reduzieren** (weniger Netzbezug)

### STATE: REDUCE_CHARGE

Reduziert die Ladeleistung schrittweise bis minimum.

```mermaid
flowchart TD
    A[STATE_REDUCE_CHARGE] --> B{Power ≤ min_power?}
    B -->|Ja| C[→ WAIT_DISCHARGE]
    B -->|Nein| D[new_power = power - step]
    D --> E[Leistung schreiben]
    E --> F[Stop]
```

### STATE: WAIT_DISCHARGE

Wartet auf Umschaltentscheidung.

```mermaid
flowchart TD
    A[STATE_WAIT_DISCHARGE] --> B{Wartezeit abgelaufen?}
    B -->|Nein| C[Stop - warten]
    B -->|Ja| D{Grid > switch_threshold?}
    D -->|Ja| E[→ DISCHARGE]
    D -->|Nein| F[→ CHARGE]
```

**Logik:** Nach `switch_delay` Sekunden wird entschieden:
- Noch Netzbezug → Wechsel zu DISCHARGE
- Kein Bezug mehr → zurück zu CHARGE

### STATE: DISCHARGE

Entlädt die Batterie und regelt die Leistung dynamisch.

```mermaid
flowchart TD
    A[STATE_DISCHARGE] --> B{Grid < -switch_threshold?}
    B -->|Ja| C[→ REDUCE_DISCHARGE]
    B -->|Nein| D{Im Deadband?}
    D -->|Ja| E[Stop - alles OK]
    D -->|Nein| F[Berechne Error]
    F --> G[error = grid - target_discharge]
    G --> H[Step aus Error-Bereich]
    H --> I[new_power = power ± step]
    I --> J{new_power ≠ power?}
    J -->|Ja| K[Leistung schreiben]
    J -->|Nein| L[Stop - unverändert]
```

**Error-Formel:** `error = grid - target_discharge`
- Grid = +50W (Bezug): error = +30 → power **erhöhen** (mehr entladen)
- Grid = -50W (Einspeisung): error = -70 → power **reduzieren** (weniger entladen)

### STATE: REDUCE_DISCHARGE

Reduziert die Entladeleistung schrittweise bis minimum.

### STATE: WAIT_CHARGE

Wartet auf Umschaltentscheidung (Spiegelbild von WAIT_DISCHARGE).

## Dynamische Schrittgröße

Die Schrittgröße passt sich automatisch an die Abweichung vom Zielwert an:

| Error-Bereich | Step | Verhalten |
|---------------|------|-----------|
| < 30 W | 0 W | Keine Änderung (Deadband) |
| 30 - 80 W | 20 W | Feinregelung |
| 80 - 150 W | 50 W | Mittlere Anpassung |
| 150 - 300 W | 100 W | Schnelle Annäherung |
| 300 - 600 W | 200 W | Große Schritte |
| > 600 W | max_step | Maximaler Schritt |

## Beispiel-Szenarien

### Szenario 1: Sonnig → Bewölkt

```
Start:  Grid = -700W, Mode = CHARGE, Power = 650W
Sprung: Grid = +200W (Bewölkt)

1. CHARGE: error = -20 - 200 = -220 → Power reduzieren
2. Power: 650 → 550 → 450 → 350 → 250 → 150 → 100W
3. REDUCE_CHARGE: Power = min_power → WAIT_DISCHARGE
4. WAIT_DISCHARGE: 20s warten
5. Prüfung: Grid = 200W < 300W (threshold) → zurück zu CHARGE
```

### Szenario 2: Dunkel → Sonnig

```
Start:  Grid = +400W, Mode = DISCHARGE, Power = 300W
Sprung: Grid = -800W (Sonne kommt)

1. DISCHARGE: error = -800 - 20 = -820 → Power reduzieren
2. Power: 300 → 200 → 100W
3. REDUCE_DISCHARGE: Power = min_power → WAIT_CHARGE
4. WAIT_CHARGE: 20s warten
5. Prüfung: Grid = -800W < -300W → Wechsel zu CHARGE
6. CHARGE: error = -20 - (-800) = +780 → Power erhöhen
```

## Debug-Ausgaben

Bei aktiviertem Debug-Logging erscheinen im HA-Log:

```
SOLIX Controller Grid=-700W | Mode=charge | Power=650W | Error=680W | Step=200W
SOLIX CHARGE 650W → 850W (Grid=-700W)
SOLIX CHARGE -> REDUCE_CHARGE (Grid=350W)
SOLIX WAIT_DISCHARGE gestartet. Grid=350W | Power=100W | Warte 20s
SOLIX WAIT_DISCHARGE beendet. Grid=320W | Schwelle=300W | Entscheidung=DISCHARGE
```

## Architektur

```mermaid
flowchart LR
    subgraph Input["Eingänge"]
        GRID["Grid-Sensor"]
        SOC["SOC-Sensor"]
        BAT["Select + Number"]
    end

    subgraph Controller["Controller"]
        INIT["Initialisierung"]
        SM["State Machine"]
        REG["Dynamischer Regler"]
    end

    subgraph Output["Ausgänge"]
        SEL["Select → charge/discharge"]
        NUM["Number → Leistung"]
    end

    GRID --> SM
    BAT --> SM
    SOC --> INIT

    SM --> REG
    REG --> SEL
    REG --> NUM
```

## Fehlerbehandlung

| Situation | Verhalten |
|-----------|-----------|
| SOC ≥ max_soc (beim Laden) | Ladung stoppen |
| SOC < min_soc (beim Entladen) | Entladung stoppen |
| Unbekannter Zustand | Initialisierung basierend auf Select-Status |
| Grid-Sensor nicht erreichbar | Letzter bekannter Wert wird verwendet |

## Dateien

- `anker_solix_zero_feedin_controller.yaml` – Das Blueprint
- `anker_solix_battery_automation_backup.yaml` – Backup der alten Version
