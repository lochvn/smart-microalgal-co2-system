# System Design

## Architecture layers

The system is organized into biological, air-handling, sensing, edge-control, communication, application, and energy layers.

```
Ambient air -> inlet CO2 sensor -> fan/pump -> microalgal chamber -> outlet CO2 sensor -> exhaust
                                        |
        pH / temperature / light sensors -> ESP32 -> Wi-Fi (MQTT or REST) -> backend -> React dashboard
                                        |
                              solar panel + battery
```

- A transparent chamber lets light reach the culture and keeps the process observable.
- A fan or pump provides controlled airflow; chamber geometry and flow path set contact time and gas-liquid transfer.
- CO2 sensors sit before and after the chamber for paired measurements, positioned to minimize exhaust re-entry and droplet exposure.
- The ESP32 validates and timestamps samples, updates a local display, and transmits telemetry over Wi-Fi.
- The backend presents current readings, historical trends, device status, and alerts.

## Biology and airflow

Ambient CO2 must cross the gas-liquid interface before cells can assimilate it, so uptake depends on interfacial area, bubble size, liquid depth, mixing, culture density, and residence time:

```
residence time tau = V_gas / Q
```

where `V_gas` is the effective gas volume in the contact region and `Q` is volumetric airflow. Higher flow processes more air but shortens contact time and raises fan energy, so low/medium/high airflow settings are compared experimentally rather than assuming maximum fan speed is best.

Preliminary culture operating ranges, to be tuned to the selected strain and medium:

- Temperature: 20-30 °C
- pH: 6.5-8.5
- Illumination: enough for photosynthesis without overheating or photoinhibition; monitor culture density to avoid self-shading

## Firmware design

Each sampling cycle: read sensors, range-check values, smooth valid measurements (moving average), attach a timestamp, update the local display, and publish telemetry. Invalid or missing values are flagged, never silently replaced; raw samples are preserved alongside any smoothed analysis field.

Telemetry record fields: `deviceId`, `timestamp` (ISO 8601), `co2_ppm`, `temperature_c`, `ph`, `light_lux`, optional `water_level`, `status`. Calibration, maintenance, and fault events go in a separate event stream.

MQTT topics:

- `algae/{deviceId}/telemetry`
- `algae/{deviceId}/status`
- `algae/{deviceId}/cmd` (authorized settings/mode changes)

REST is an acceptable first implementation; field names and meaning stay identical across transports. During network outages the device keeps sampling, buffers records locally with original timestamps, and forwards them on reconnection (store-and-forward). The dashboard shows the device as offline after a configured interval instead of presenting stale data as current.

## Dashboard design

React + TypeScript + Tailwind CSS, with five views:

- **Overview** - latest CO2, temperature, pH, and light values with units, status indicators, and last-update time
- **Trends** - time-series plots over selectable intervals; missing-data gaps stay visible
- **Alerts** - threshold violations with parameter, value, threshold, timestamp, and recovery status
- **Device Status** - connectivity, last-seen time, fault flags
- **Settings** - sampling interval, thresholds, demonstration-mode control

Demonstration mode uses generated values to verify the interface and alert workflow. Simulated samples must be clearly labelled and excluded from experimental datasets.

## Control strategy

Threshold-based control for the first prototype, because it is transparent and testable:

- Fan/pump runs at a fixed, experimentally selected setting within a safe range; adaptive control comes only after the airflow-response relationship is measured.
- LED grow light activates only after illumination stays below a threshold for a defined duration, with hysteresis and minimum on/off times to avoid rapid switching; disabled at low battery, with the change logged.
- Alerts raise on pH/temperature/CO2/water-level threshold crossings and clear only after recovery into range.
- On important sensor failure, enter a fail-safe state and do not use invalid measurements for control decisions.
