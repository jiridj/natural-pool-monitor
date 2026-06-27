# Implementation Roadmap

This document sequences the build of the Natural Pool Monitor from repository setup through field validation. Each phase has a clear goal, concrete deliverables, dependencies, and exit criteria.

For project context see [PROJECT.md](PROJECT.md). For file layout rules see [STRUCTURE.md](STRUCTURE.md).

## How to use this roadmap

- Complete phases in order — later phases depend on earlier ones.
- Mark a phase complete only when all exit criteria are met.
- Do not rely on analog sensor values in Home Assistant automations until Phase 8 (calibration) is done.
- Prefer adding new files over editing core files (see STRUCTURE.md).

## Phase overview

```mermaid
flowchart TD
    P0[Phase0_DocsAndSkeleton]
    P1[Phase1_ESPHomeFoundation]
    P2[Phase2_ADCAndSharedFilters]
    P3[Phase3_TemperatureSensor]
    P4[Phase4_WaterLevelSensor]
    P5[Phase5_pH_Sensor]
    P6[Phase6_ORP_Sensor]
    P7[Phase7_EC_Sensor]
    P8[Phase8_CalibrationWorkflow]
    P9[Phase9_HomeAssistantIntegration]
    P10[Phase10_DashboardsAndAutomations]
    P11[Phase11_FieldValidation]
    P12[Phase12_FutureExpansion]

    P0 --> P1
    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> P5
    P5 --> P6
    P6 --> P7
    P7 --> P8
    P8 --> P9
    P9 --> P10
    P10 --> P11
    P11 --> P12
```

---

## Phase 0 — Documentation and repository skeleton

**Status:** complete

**Goal:** Establish the documentation layout and empty directory structure so later phases have a consistent home.

**Depends on:** —

**Deliverables:**

- `README.md` at repository root
- `docs/PROJECT.md`, `docs/STRUCTURE.md`, `docs/roadmap.md`
- Empty directory placeholders: `esphome/`, `homeassistant/`, `tools/`

**Exit criteria:**

- [x] Repository layout matches STRUCTURE.md
- [x] All documentation links resolve

---

## Phase 1 — ESPHome foundation

**Status:** not started

**Goal:** Flash a bare ESP32 with ESPHome that connects to Wi-Fi and exposes diagnostic entities — no sensors yet.

**Depends on:** Phase 0

**Deliverables:**

- `esphome/pool-monitor.yaml` — thin entry point, package imports only
- `esphome/secrets.yaml.example` — template for credentials (real `secrets.yaml` stays local)
- `esphome/packages/base.yaml` — ESPHome core, logger, API, OTA, preferences
- `esphome/packages/wifi.yaml`
- `esphome/packages/diagnostics.yaml` — uptime, Wi-Fi RSSI, restart reason, free heap
- `docs/architecture.md` — high-level data flow (ESP32 → ESPHome → Home Assistant)
- `docs/hardware.md` — sensor list, ESP32 board notes
- `docs/wiring.md` — pin assignments, ADC channels

**Exit criteria:**

- [ ] Device flashes successfully via ESPHome
- [ ] Connects to Wi-Fi and recovers after reboot
- [ ] Appears in Home Assistant with diagnostic entities only

**Notes:** Keep `pool-monitor.yaml` minimal. All configuration lives in packages.

---

## Phase 2 — ADC infrastructure and shared filtering

**Status:** not started

**Goal:** Set up shared analog input infrastructure and reusable filter templates before adding water quality sensors.

**Depends on:** Phase 1

**Deliverables:**

- `esphome/packages/adc.yaml` — ADC attenuation, sampling configuration
- `esphome/packages/common_filters.yaml` — averaging and spike rejection templates
- Sequential read strategy documented in `docs/architecture.md` (settling time between analog sensors)

**Exit criteria:**

- [ ] Raw ADC test entity reads stable values
- [ ] Shared filters are importable from sensor files without duplication
- [ ] Sequential read approach is documented and agreed before sensor work begins

**Notes:** pH, ORP, and EC share the ADC. Read them sequentially with configurable settling time — do not read all channels simultaneously.

---

## Phase 3 — Water temperature sensor

**Status:** not started

**Goal:** Add the first real sensor and validate the end-to-end pipeline from hardware to Home Assistant.

**Depends on:** Phase 2

**Deliverables:**

- `esphome/sensors/temperature.yaml`

**Exit criteria:**

- [ ] Water temperature entity visible in Home Assistant with a human-readable name
- [ ] Readings stable over 24 hours
- [ ] Sensor file is independently removable without breaking other packages

**Notes:** Temperature is the simplest sensor — use it to prove the modular sensor pattern before tackling analog chemistry sensors.

---

## Phase 4 — Water level sensor

**Status:** not started

**Goal:** Add liquid level monitoring and establish the foundation for leak detection.

**Depends on:** Phase 3

**Deliverables:**

- `esphome/sensors/water_level.yaml`
- `docs/sensors.md` — per-sensor notes (start with water level and temperature)

**Exit criteria:**

- [ ] Water level entity exposed in Home Assistant
- [ ] Raw or diagnostic values available for troubleshooting
- [ ] Sensor independently removable and calibratable

---

## Phase 5 — pH sensor

**Status:** not started

**Goal:** Add the first analog chemistry sensor with configurable calibration and diagnostic raw values.

**Depends on:** Phase 4

**Deliverables:**

- `esphome/sensors/ph.yaml`
- Calibration constants in ESPHome config (not in code)
- ADC raw diagnostic entity for pH channel

**Exit criteria:**

- [ ] pH value entity stable after filtering
- [ ] Calibration adjustable without code changes
- [ ] Sequential ADC read with settling time verified for pH channel

---

## Phase 6 — ORP sensor

**Status:** not started

**Goal:** Add ORP monitoring with documentation that reflects natural-pool interpretation.

**Depends on:** Phase 5

**Deliverables:**

- `esphome/sensors/orp.yaml`
- Natural-pool interpretation of ORP noted in `docs/sensors.md`

**Exit criteria:**

- [ ] ORP entity exposed in Home Assistant
- [ ] Documentation states that values are for trend analysis, not chlorinated-pool thresholds
- [ ] Sequential ADC reads continue to work with pH and ORP both active

**Notes:** ORP in a biological natural pool has different meaning than in a chlorinated pool. Automations must compare against historical baselines, not commercial pool limits.

---

## Phase 7 — EC (conductivity) sensor

**Status:** not started

**Goal:** Complete the sensor suite with electrical conductivity and verify all five sensors run together.

**Depends on:** Phase 6

**Deliverables:**

- `esphome/sensors/ec.yaml`
- `docs/sensors.md` updated with EC notes

**Exit criteria:**

- [ ] All five sensors (temperature, water level, pH, ORP, EC) running simultaneously
- [ ] Sequential analog reads with settling time verified under full sensor load
- [ ] Each sensor independently removable

---

## Phase 8 — Calibration workflow

**Status:** not started

**Goal:** Make pH, ORP, and EC calibratable using documentation alone, with constants living in config.

**Depends on:** Phase 7

**Deliverables:**

- `docs/calibration.md` — step-by-step procedures for pH, ORP, and EC
- `tools/calibration_scripts/` — optional analysis helpers

**Exit criteria:**

- [ ] Each analog sensor calibratable following `docs/calibration.md` alone
- [ ] Calibration constants stored in ESPHome config, not source code
- [ ] Post-calibration readings are stable and repeatable

**Notes:** Do not build water quality automations on uncalibrated analog sensor values. Complete this phase before Phase 10 alert tuning.

---

## Phase 9 — Home Assistant integration

**Status:** not started

**Goal:** Organize all ESPHome entities in Home Assistant with sensible names, areas, and helpers.

**Depends on:** Phase 8

**Deliverables:**

- `homeassistant/helpers.yaml`
- Device and entity organization documented (area, naming convention)

**Exit criteria:**

- [ ] All ESPHome entities visible in Home Assistant
- [ ] Entities use human-readable names and are assigned to a pool area
- [ ] Helpers defined for values used across automations

---

## Phase 10 — Dashboards and automations

**Status:** not started

**Goal:** Give the operator a single monitoring view and useful alerts for system health, water quality trends, and leaks.

**Depends on:** Phase 9

**Deliverables:**

- `homeassistant/dashboards/pool.yaml` — current values and trend charts
- `homeassistant/automations/alerts_system_health.yaml` — offline, restart, invalid readings
- `homeassistant/automations/alerts_water_quality.yaml` — trend and rate-of-change alerts
- `homeassistant/automations/leak_detection.yaml` — water level trend monitoring

**Exit criteria:**

- [ ] Operator can monitor the pool from a single dashboard
- [ ] System health alerts fire on connectivity loss and invalid readings
- [ ] Water quality alerts use trend/rate-of-change logic, not commercial pool limits
- [ ] Leak detection automation responds to sustained water level drop

**Notes:** Water quality alerts should detect significant changes from baseline, not absolute thresholds designed for chlorinated pools.

---

## Phase 11 — Field validation and v1 sign-off

**Status:** not started

**Goal:** Confirm the system meets long-term reliability targets before calling v1 complete.

**Depends on:** Phase 10

**Deliverables:**

- Baseline measurement log (typical ranges for each sensor)
- Filter and update interval tuning notes added to relevant docs
- Any issues found during soak testing documented

**Exit criteria:**

- [ ] System runs continuously for weeks without manual intervention
- [ ] Recovers automatically after power failure
- [ ] Measurements are stable and repeatable
- [ ] Meets all success criteria in [PROJECT.md](PROJECT.md)

---

## Phase 12 — Future expansion

**Status:** not started (out of v1 scope)

**Goal:** Document planned additions without implementing them in v1.

**Depends on:** Phase 11

**Potential additions:**

- Additional temperature probes
- Flow measurement
- Solar heating integration
- Weather station
- Dissolved oxygen
- Maintenance reminders
- Historical statistics and long-term analytics

**Notes:** Each future feature should be added as a new sensor file, package, or Home Assistant automation per STRUCTURE.md. Do not refactor existing files unless strictly necessary.

---

## Version milestones

| Milestone | Phases | Description |
|-----------|--------|-------------|
| v0.1 | 0–1 | Docs and ESPHome foundation |
| v0.5 | 2–7 | All sensors reading in Home Assistant |
| v0.8 | 8–9 | Calibrated and organized in Home Assistant |
| v1.0 | 10–11 | Dashboard, alerts, field validated |
