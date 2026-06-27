# Repository Structure & File Organization Rules

## Purpose

This document defines how the Natural Swimming Pool Monitoring project must be structured. The goal is to keep the codebase modular, maintainable, and easy to extend over time as new sensors and features are added.

The system will evolve, so the structure should optimize for:
- separation of concerns
- reuse via ESPHome packages
- clear ownership of configuration vs logic
- ease of debugging and calibration
- safe long-term growth (avoid monolithic YAML)

---

# Top-Level Repository Structure

The repository MUST follow this structure:

```
natural-pool-monitor/
│
├── README.md
│
├── docs/
│   ├── PROJECT.md
│   ├── STRUCTURE.md
│   ├── commits.md
│   ├── architecture.md
│   ├── hardware.md
│   ├── wiring.md
│   ├── calibration.md
│   ├── sensors.md
│   └── roadmap.md
│
├── esphome/
│   ├── pool-monitor.yaml
│   │
│   ├── packages/
│   │   ├── base.yaml
│   │   ├── wifi.yaml
│   │   ├── diagnostics.yaml
│   │   ├── adc.yaml
│   │   └── common_filters.yaml
│   │
│   ├── sensors/
│   │   ├── temperature.yaml
│   │   ├── ph.yaml
│   │   ├── orp.yaml
│   │   ├── ec.yaml
│   │   └── water_level.yaml
│   │
│   └── secrets.yaml
│
├── homeassistant/
│   ├── dashboards/
│   │   └── pool.yaml
│   │
│   ├── automations/
│   │   ├── alerts_water_quality.yaml
│   │   ├── alerts_system_health.yaml
│   │   └── leak_detection.yaml
│   │
│   └── helpers.yaml
│
└── tools/
    ├── calibration_scripts/
    ├── test_data/
    └── analysis_notebooks/
```

---

# Core Design Rules

## 1. ESPHome MUST be modular

No monolithic sensor definitions inside `pool-monitor.yaml`.

Instead:

- `pool-monitor.yaml` is ONLY an entry point
- all logic must be imported via `packages/` or `sensors/`

Example rule:
- Wi-Fi config → `packages/wifi.yaml`
- ADC config → `packages/adc.yaml`
- diagnostics → `packages/diagnostics.yaml`
- each sensor → its own file in `sensors/`

---

## 2. Separation of concerns

### ESPHome layer
Responsible for:
- reading sensors
- filtering raw data
- exposing entities to Home Assistant

NOT responsible for:
- automations
- dashboards
- long-term analytics

---

### Home Assistant layer
Responsible for:
- dashboards
- alerts
- automations
- derived metrics
- trend analysis

---

### tools/ folder
Used for:
- calibration analysis
- sensor validation
- offline debugging
- data exploration

This is optional but strongly encouraged for EC/pH/ORP calibration work.

---

## 3. Sensor design standard

Each sensor file in `esphome/sensors/` MUST follow this pattern:

- input (raw ADC or digital sensor)
- calibration mapping (if needed)
- optional filtering
- output entity

Each sensor must be:
- independently removable
- independently calibratable
- not dependent on other sensors

---

## 4. Shared logic

Any shared logic must go into:

```
esphome/packages/
```

Examples:
- Wi-Fi configuration
- logging configuration
- ADC settings
- common filters
- diagnostics sensors

No duplication across sensor files is allowed.

---

## 5. Secrets management

- All secrets MUST be in `secrets.yaml`
- No hardcoded credentials anywhere
- No Wi-Fi credentials in main YAML files

---

## 6. Home Assistant structure rules

- Dashboards MUST be separated from automations
- Automations MUST be grouped by purpose:
  - water quality alerts
  - system health
  - leak detection

Avoid mixing unrelated automations.

---

## 7. Extensibility requirement

The structure MUST support future additions without refactoring existing files.

Future additions include:
- flow sensors
- multiple temperature probes
- solar heating system
- weather station integration

New features should always be added as:
- new sensor file OR
- new package OR
- new HA automation

Never modify core files unless strictly necessary.

---

## 8. Stability principle

The system is a 24/7 environmental monitoring system.

Therefore:
- prioritize stability over clever abstractions
- avoid experimental ESPHome features unless necessary
- avoid tight coupling between components
- ensure restart-safe behavior

---

## 9. Naming conventions

- sensors: `snake_case`
- entities: human-readable names in Home Assistant
- files: lowercase with hyphens or underscores
- packages: descriptive functional names

Examples:
- `water_temperature.yaml`
- `ph_sensor.yaml`
- `water_level.yaml`

---

## 10. Cursor development expectation

When Cursor proposes changes:
- prefer creating new modular files over editing large ones
- avoid merging unrelated concerns
- explain where each piece belongs in the structure
- always respect separation between ESPHome and Home Assistant
- use [commit message conventions](commits.md) when creating commits

---

# Success Criteria

The repository should remain:
- readable after 6–12 months of no changes
- easy to extend without redesign
- robust enough for permanent outdoor deployment
- understandable without needing to inspect every file
