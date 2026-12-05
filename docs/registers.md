# Registers read in addition to the upstream package

Source: Genvex [“Modbus Communication Optima 250, Design Panel SW 3.1”](https://github.com/heinekmadsen/esphome_components/blob/1.0.4-stable/components/genvexv2/Betjeningsvejledning_Modbus_Communication_OPT250_V3.1_20.11.14_EN.pdf) (20.11.2014), p. 6–7.
Holding registers (4x, function 03) correspond to the panel's service menu items; the raw value is
converted as `(raw + offset) × resolution`. All are **read only** in this configuration.

| Holding | Menu | Setting | Offset | Resolution | Range |
|---|---|---|---|---|---|
| 0 | 01 | Temperature setpoint (°C) | +100 | 0.1 | 10.0–30.0 |
| 1 | 02 | Preheat on/off | | | 0–1 |
| 2 | 03 | Reheat on/off | | | 0–1 |
| 3 | 04 | Timer level 3–4 on/off | | | 0–1 |
| 4 | 05 | Filter change interval (months, 0 = off) | | | 0–6 |
| 5 | 06 | Humidity control on/off | | | 0–1 |
| 6–8 | 10–12 | Supply fan level 1–3 (%) | | | 0–100 |
| 9–11 | 13–15 | Extract fan level 1–3 (%) | | | 0–100 |
| 12 | 16 | T2 adjustment (°C) | −50 | 0.1 | −5.0–0.0 |
| 13 | 17 | Level 3–4 duration (h) | | | 1–9 |
| 14 | 18 | Stop at filter change on/off | | | 0–1 |
| 15 | 19 | Control mode (0 room, 1 supply, 2 extract) | | | 0–2 |
| 16 | 20 | Preheat temperature (°C) | −150 | 0.1 | −15.0–0.0 |
| 17 | 21 | Bypass max (°C) | | 0.1 | 1.0–10.0 |
| 18 | 22 | Water regulation interval (s) | | | 1–250 |
| 19 | 23 | Power regulation interval (min) | | | 1–30 |
| 20 | 24 | Frost reduction (°C) | | 0.1 | 0.0–10.0 |
| 21 | 25 | Frost protection on/off | | | 0–1 |
| 22 | 26 | Frost default (°C) | | 0.1 | 0.0–10.0 |
| 23 | 27 | Aux relay R9 | | | 0–5 |
| 24 | 28 | Stop unit on/off | | | 0–1 |
| 25 | 29 | End bypass at low fresh air T3 (°C) | | | 0–20 |
| 26 | 30 | Modbus mode (0 off, 1 9600, 2 19200) | | | 0–2 |
| 27 | 31 | Modbus address | | | 1–247 |
| 28 | 32 | Humidity max temperature (°C) | | | 5–25 |
| 29 | 33 | Humidity max value (%) | | | 35–85 |
| 30 | 34 | Humidity fan speed (%) | | | 5–30 |
| 31 | 35 | Humidity regulation time (min) | | | 1–60 |
| 100 | – | Panel fan level (0 off, 1–4) | | | 0–4 |
| 106 | – | Timer K2 (0 off, 1–9 h) | | | 0–9 |

Input registers (3x, function 04) used additionally:

| Input | Value | Notes |
|---|---|---|
| 11 | Humidity calculated setpoint (%) | |
| 108 / 109 | Supply / extract fan RPM | 0 if the fans have no tacho feedback (as on our unit) |
| 200 / 201 | Firmware controller / panel | ×0.1 |

Alarm bits (input 101): bit0 external stop, bit1 main filter, bit2 high pressure, bit3 frost,
bit4 comm error panel→controller, bit5 external filter, bit6 fan speed.

## Example readout (LG 317 TB, December, level 2)

T3 11.0 °C (outdoor air via an earth duct), T1 20.2 °C, T7 21.1 °C, T4 12.9 °C → heat recovery
≈ 91 %. Filter change interval was 0 (= no filter reminder) from the factory/installer; worth checking
on your unit.
