# Smart IoT-Based Microalgal CO2 Carbon Capture and Monitoring System

Design documentation for a compact, solar-assisted, IoT-enabled microalgal system for investigating localized CO2 biofixation in outdoor/roadside environments.

Maintained by [Srilochan Patteboyina](https://github.com/lochvn).

## Status

**Design stage.** This repository publishes the system design and validation methodology. It does not report measured CO2-removal performance: full physical integration, biological trials, and outdoor validation are still pending, and the dashboard design currently operates in demonstration mode with simulated data.

## The idea

Microalgae absorb CO2 during photosynthesis, but whether a compact roadside unit can produce a repeatable, measurable inlet-to-outlet CO2 difference is an open engineering question. Ambient CO2 is dilute, light and temperature vary, and airflow trades off against contact time and power use.

This design instruments that question end to end:

- Transparent microalgal culture chamber with forced-air circulation
- Paired inlet/outlet NDIR CO2 sensing
- ESP32 edge controller with environmental sensing (temperature, pH, light)
- Solar-assisted power with battery storage
- Web dashboard for live readings, trends, alerts, and device status
- Timestamped telemetry with data validation and store-and-forward during network outages

## Documentation

| Document | Contents |
| --- | --- |
| [System design](docs/system-design.md) | Architecture layers, airflow/biology design, firmware and dashboard design |
| [Hardware and power](docs/hardware-and-power.md) | Sensor interfaces, ESP32 interfacing notes, solar energy budget |
| [Validation plan](docs/validation-plan.md) | Calibration, baselines, experiments, metrics, and reporting rules |

## Key design parameters

- Initial culture ranges (to be tuned per strain): 20-30 °C, pH 6.5-8.5
- Preliminary energy budget: ~120 Wh/day, candidate 50 W panel, 12 V ~40 Ah battery (design estimates, not measured)
- Telemetry: MQTT topics `algae/{deviceId}/telemetry`, `.../status`, `.../cmd`, or REST for a first implementation
- Dashboard stack: React, TypeScript, Tailwind CSS

## What this project does not claim

- No verified CO2 removal efficiency or oxygen production rate yet
- No particulate-matter removal (no PM filtration stage in the design)
- No proven improvement to surrounding roadside air; claims are limited to the measured treatment stream
- No verified energy autonomy until loads and solar generation are measured

## Licence

MIT - see [LICENSE](LICENSE).
