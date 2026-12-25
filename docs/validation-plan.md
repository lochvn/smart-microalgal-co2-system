# Validation Plan

The goal is to determine whether a repeatable inlet-to-outlet CO2 difference can be obtained under practical operating conditions - and to report inconclusive results as inconclusive.

## Calibration and data quality

- **Paired CO2 sensors:** before each test series, expose both sensors to the same ambient air after warm-up; log their relative offset with date, sensor IDs, and conditions. Repeat co-location checks during long tests to catch drift. Log humidity/pressure where possible.
- **pH:** calibrate with at least two buffer solutions bracketing the operating range; store coefficients and date as an event.
- **Temperature/light:** check against reference instruments.
- **Records:** every sample carries device ID, ISO 8601 timestamp, and a validity flag. Raw values are preserved; smoothing is a separate analysis field. Calibration and maintenance events are stored alongside readings.

## Metrics

- Concentration difference: `dC = C_in - C_out`
- Apparent removal efficiency: `eta (%) = [(C_in - C_out) / C_in] x 100`
- Estimated mass capture rate from measured airflow and concentration difference, using consistent units and measured pressure/temperature
- Energy-specific capture: mass rate divided by total electrical power (fan/pump, LED, controller, other loads)
- Culture stability, data completeness (valid / expected samples x 100), and system uptime

A positive difference counts only if it exceeds the empty-chamber baseline and combined sensor uncertainty.

## Experiment sequence

1. Sensor calibration and **empty-chamber baseline** (quantifies offset, leakage, and plumbing effects before any biology)
2. Airflow assessment at low, medium, and high settings, with measured volumetric flow rather than PWM inference
3. Illumination comparison: natural, LED-assisted, and combined
4. Multi-day culture monitoring for pH and temperature stability
5. Outdoor pilot testing

Each condition is repeated at least three times. Report valid sample count, mean, standard deviation, and data completeness. Record strain, inoculum condition, culture volume, nutrient medium, culture density, chamber geometry, illumination, temperature, pH, measured airflow, sensor models, calibration dates, sampling interval, and test duration with every result.

## Dashboard functional checks

Before biological experiments: reject missing/out-of-range values, verify telemetry schema, confirm live updates, raise and clear alerts, show offline status after connection loss, validate demonstration-mode labelling, check safe fan/LED switching, and confirm store-and-forward recovery. Document input, expected behaviour, observed behaviour, and pass/fail for each check.

## Outdoor deployment notes

- Weather-resistant housing, protected wiring, separation of electronics from liquid culture, maintenance access; shade/ventilate against solar heating without blocking photosynthetically useful light.
- Place inlet/outlet sampling points so exhaust cannot be drawn back into the inlet; log traffic, wind, and background CO2 context.
- A lower outlet concentration does not by itself prove a detectable improvement in surrounding roadside air; claims stay limited to the measured treatment stream without a separate dispersion study.

## Known risks

- Dilute roadside CO2: inlet/outlet difference may approach sensor resolution
- NDIR sensitivity to humidity, pressure, and drift
- Culture contamination, thermal stress, nutrient deficiency
- Fan/pump/LED demand exceeding solar supply in poor weather
- Water ingress and network interruptions

Mitigations: calibration logs, empty-chamber baseline, local data storage, sealed electronics, temperature/pH alerts, and measured rather than assumed energy budgets.
