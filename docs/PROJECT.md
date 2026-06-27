# Natural Swimming Pool Monitoring Station

## Project Overview

This project implements a DIY monitoring station for a natural swimming pool using an ESP32, ESPHome, and Home Assistant.

The objective is to build a reliable, low-maintenance monitoring system that continuously measures water quality and environmental conditions. The focus is on long-term trend analysis rather than laboratory-grade accuracy.

The system should:

- Run completely locally (no cloud services)
- Integrate seamlessly with Home Assistant
- Be modular and easy to extend
- Be suitable for permanent outdoor installation
- Be easy to calibrate and maintain
- Prioritize reliability over complexity

---

# About the Pool

The pool is a natural swimming pool inspired by David Pagan Butler's design principles.

Characteristics:

- No chlorine or chemical disinfection
- Biological filtration
- No fish
- Circulation is provided by an AquaForte AP80 air pump driving an airlift
- No conventional circulation pump
- No heating system (may be added later)
- Water quality is maintained biologically

Because this is a natural swimming pool, measurements such as ORP should **not** be interpreted using chlorinated swimming pool guidelines.

The monitoring system should therefore focus on detecting trends and changes over time rather than comparing values against commercial swimming pool standards.

---

# Hardware

## Controller

- ESP32

## Software

- ESPHome
- Home Assistant

## Sensors

Current hardware consists of:

- Waterproof water temperature sensor
- DFRobot Analog pH Sensor
- DFRobot Analog ORP Sensor
- DFRobot Analog Electrical Conductivity (EC) Sensor
- DFRobot Liquid Level Transmitter

Assume these sensors are permanently installed.

---

# Design Philosophy

The project should emphasize:

- Simplicity
- Reliability
- Modularity
- Readability
- Maintainability
- Extensibility

Avoid unnecessary complexity.

Design the software so additional sensors can easily be added without restructuring the project.

---

# Sensor Handling

The pH, ORP and EC sensors are analog sensors.

The implementation should:

- Read analog sensors sequentially
- Allow settling time between readings
- Support configurable averaging
- Filter obvious spikes
- Support calibration constants
- Allow future temperature compensation

Calibration values should be configurable without modifying code.

---

# Home Assistant Integration

Expose all sensors as native ESPHome entities.

Each sensor should provide:

- Current value
- Status
- Diagnostics where appropriate

Use human-readable names.

Future dashboards and automations will be built in Home Assistant.

---

# Diagnostics

Include useful diagnostics such as:

- ESP uptime
- Wi-Fi RSSI
- Restart reason
- Free heap memory
- Sensor read failures
- Invalid sensor readings
- ADC raw values (where useful)

Diagnostics should make troubleshooting easy.

---

# Configuration

Avoid hardcoded values.

Centralize configurable settings including:

- Update interval
- Averaging window
- Calibration constants
- ADC configuration
- Logging level
- Sensor enable/disable

---

# Code Quality

The project should follow good embedded software engineering practices.

Priorities:

- Modular code
- Well documented
- Small reusable components
- No duplicated logic
- Consistent naming
- Easy debugging

Assume the codebase will continue growing over time.

---

# Repository Structure

Organize the repository similarly to:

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
│   ├── packages/
│   ├── sensors/
│   │   ├── temperature.yaml
│   │   ├── ph.yaml
│   │   ├── orp.yaml
│   │   ├── ec.yaml
│   │   └── water_level.yaml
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

Use ESPHome packages where appropriate to keep configuration modular.

---

# Future Expansion

The architecture should be designed to support future additions without major restructuring.

Potential future sensors include:

- Additional temperature sensors
- Flow measurement
- Solar heating
- Weather station
- Dissolved oxygen
- Maintenance reminders
- Historical statistics

These are **not** part of the initial implementation.

---

# Success Criteria

The finished system should:

- Run continuously for months
- Recover automatically after power failures
- Produce stable, repeatable measurements
- Require minimal maintenance
- Integrate cleanly with Home Assistant
- Be straightforward to extend

---

# Development Guidelines for Cursor

Act as an experienced embedded software engineer with expertise in ESPHome, Home Assistant, and ESP32 development.

When proposing implementations:

- Prefer simple solutions over clever ones.
- Explain architectural decisions.
- Keep files small and modular.
- Avoid premature optimization.
- Ask for clarification before making assumptions that affect hardware design.
- Preserve backwards compatibility where possible.
- Document all non-obvious implementation decisions.
- Follow [commit message conventions](commits.md) for all git commits.

Treat this as a long-term engineering project rather than a quick prototype.
