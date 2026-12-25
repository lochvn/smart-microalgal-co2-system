# Hardware and Power

## Sensor and actuator interfaces

Exact pin assignments depend on the final modules and must be verified against their electrical specifications.

| Parameter / device | Candidate interface | Purpose |
| --- | --- | --- |
| CO2 (two NDIR sensors) | UART or I2C | Inlet/outlet comparison |
| Temperature probe | One-wire | Culture temperature |
| pH probe + conditioner | ESP32 ADC1 | Culture condition |
| Light sensor | I2C | Illumination monitoring |
| Water-level sensor (optional) | Digital input | Leakage / evaporation alert |
| Fan or pump | PWM via MOSFET driver | Controlled airflow |
| LED grow light | Digital/PWM via driver | Supplemental illumination |

Oxygen and particulate sensors are not part of the current core sensor set; they may be added in a later roadside configuration.

## Interfacing notes

- The pH electrode produces a small analogue signal and needs a conditioning board; two-point calibration with buffer solutions is planned.
- Prefer ESP32 ADC1 for analogue inputs while Wi-Fi is active, since ADC2 can conflict with wireless operation on some ESP32 variants.
- NDIR sensors need warm-up time and paired calibration checks (see validation plan).
- Drive fan, pump, and LED loads through transistor/MOSFET driver circuits, never directly from GPIO pins.
- House electronics separately from the culture vessel: sealed enclosures, cable glands, and drip loops to reduce water-ingress risk.

## Solar-assisted power

Preliminary daily energy budget (design assumptions, to be replaced with measured consumption):

| Load | Power | Daily use | Energy/day |
| --- | --- | --- | --- |
| ESP32, sensors, display | 1 W | 24 h | 24 Wh |
| Fan / pump | 3 W | 12 h | 36 Wh |
| LED grow light | 10 W | 6 h | 60 Wh |
| **Total** | | | **120 Wh** |

Sizing estimates:

- Panel: `P_panel = E_day / (PSH x eta_sys)` = 120 / (4 x 0.7) ≈ 43 W, so a **50 W panel** is the initial candidate.
- Battery: two days of backup at 0.5 depth of discharge gives 480 Wh, i.e. about **12 V, 40 Ah**.

These figures do not establish energy autonomy. Actual generation depends on irradiance, orientation, shading, weather, and conversion losses. The LED is the largest assumed load, so it runs only when ambient light stays below a configured threshold. Energy autonomy is reported only after generation, per-load consumption, battery state, and downtime are measured over multiple representative days.
