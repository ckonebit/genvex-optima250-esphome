# Entities in Home Assistant

Entity IDs are built from the device's `friendly_name` and the entity name. With the default
`friendly_name: Ventilation` they look like below; with another name (e.g. `Lüftung`) the prefix
changes accordingly (`sensor.luftung_genvex_temp_t1`). ✏️ = writes to the unit.

If the device is already **assigned to an area** when an entity first appears (e.g. after adding
sensors in a later firmware), Home Assistant may put the area in front:
`sensor.utility_room_ventilation_menu_05_…`. Search by name if an ID below is not found; existing IDs
never change on their own.

## From the upstream package (`genvexv2/optima250.yaml`)

### Measurements

| Entity ID (default) | Meaning | Register |
|---|---|---|
| `sensor.ventilation_genvex_temp_t1` | T1 supply air after the heat exchanger (into the rooms), °C | input 0 |
| `sensor.ventilation_genvex_temp_t3` | T3 outdoor air before the heat exchanger, °C | input 2 |
| `sensor.ventilation_genvex_temp_t4` | T4 exhaust air after the heat exchanger (to outside), °C | input 3 |
| `sensor.ventilation_genvex_temp_t7` | T7 extract air from the rooms, °C (used as current temperature of the climate entity) | input 6 |
| `sensor.ventilation_genvex_temp_t2_panel` | T2 temperature at the wall panel, °C | input 9 |
| `sensor.ventilation_genvex_messured_humidity` | relative humidity of the extract air, % (sic, upstream spelling) | input 10 |
| `sensor.ventilation_genvex_efficiency` | heat recovery efficiency, % (calculated from T1, T3, T7) | – |
| `sensor.ventilation_genvex_inlet_fan` | supply fan, % | input 102 |
| `sensor.ventilation_genvex_extract_fan` | extract fan, % | input 103 |
| `sensor.ventilation_genvex_bypass` | bypass damper, % | input 104 |
| `sensor.ventilation_genvex_watervalve` | water valve (reheat coil), % | input 105 |
| `sensor.ventilation_genvex_humidity_fan_control` | humidity correction of the fans, **raw**: 100 = 0 %, 97 = −3 %, 200 = +100 % | input 106 |
| `binary_sensor.ventilation_genvex_bypass_onoff` | bypass open | input 107 |
| `sensor.ventilation_genvex_alarm` | alarm text from the bits (filter, frost, comm error …) | input 101 |
| `sensor.ventilation_genvex_air_quality_index_humidity_aqi` | humidity rated as text | – |
| `binary_sensor.ventilation_genvex_controller_status` | Modbus connection to the unit | – |

### Control and settings

| Entity ID (default) | Meaning | Register |
|---|---|---|
| ✏️ `select.ventilation_genvex_speed_mode` | **fan level** 0 (off) – 4, same as the panel buttons | holding 100 |
| ✏️ `number.ventilation_genvex_ventilation_speed` | the same level as a number | holding 100 |
| ✏️ `select.ventilation_genvex_timer` | timer for level 3–4 (off, 1–9 h) | holding 106 |
| ✏️ `climate.ventilation_genvex` | target temperature (menu 01) and level; **can switch the unit off** | holding 0 / 100 |
| ✏️ `number.ventilation_genvex_target_temp` | target temperature, menu 01 | holding 0 |
| ✏️ `number.ventilation_genvex_step_1_inlet_speed` … `step_3_…` | supply fan % for level 1–3, menu 10–12 | holding 6–8 |
| ✏️ `number.ventilation_genvex_step_1_outlet_speed` … `step_3_…` | extract fan % for level 1–3, menu 13–15 | holding 9–11 |
| ✏️ `number.ventilation_genvex_bypass_open_max_temp` | **misnamed**: menu 21 “Bypass max” | holding 17 |
| ✏️ `number.ventilation_genvex_bypass_close_on_low_inlet_temp_diff_from_target_temp` | **misnamed**: menu 29 “end bypass when T3 is below … °C” (absolute, not a difference) | holding 25 |
| `binary_sensor.ventilation_genvex_on_off_possible_on_k1` | **misnamed**: menu 28 “stop unit” | holding 24 |
| `binary_sensor.ventilation_genvex_preheat_onoff` | preheat on, menu 02 | holding 1 |

Level 4 has no fan settings over Modbus; it runs at the unit's maximum.

## Added by this configuration (read only, diagnostic)

| Entity ID (default) | Meaning | Register |
|---|---|---|
| `sensor.ventilation_menu_03_reheat_on_1` | reheat on/off | holding 2 |
| `sensor.ventilation_menu_04_timer_level_3_4_on_1` | timer level 3–4 on/off | holding 3 |
| `sensor.ventilation_menu_05_filter_change_interval` | **filter change interval** in months, 0 = no filter alarm | holding 4 |
| `sensor.ventilation_menu_06_humidity_control_on_1` | humidity control on/off | holding 5 |
| `sensor.ventilation_menu_16_t2_adjustment` | T2 correction, °C | holding 12 |
| `sensor.ventilation_menu_17_level_3_4_duration` | duration level 3–4, h | holding 13 |
| `sensor.ventilation_menu_18_stop_at_filter_change_on_1` | stop unit at filter alarm | holding 14 |
| `sensor.ventilation_menu_19_control_mode_0_room_1_supply_2_extract` | control mode | holding 15 |
| `sensor.ventilation_menu_20_preheat_temperature` | preheat temperature, °C | holding 16 |
| `sensor.ventilation_menu_24_frost_reduction` | frost reduction, °C | holding 20 |
| `sensor.ventilation_menu_25_frost_protection_on_1` | **frost protection** on/off | holding 21 |
| `sensor.ventilation_menu_26_frost_default` | frost default, °C | holding 22 |
| `sensor.ventilation_menu_27_aux_relay_r9` | function of aux relay R9 | holding 23 |
| `sensor.ventilation_menu_32_humidity_max_temperature` | humidity control max temperature, °C | holding 28 |
| `sensor.ventilation_menu_33_humidity_max_value` | humidity limit, % | holding 29 |
| `sensor.ventilation_menu_34_humidity_fan_boost` | fan boost at high humidity, % | holding 30 |
| `sensor.ventilation_menu_35_humidity_regulation_time` | humidity regulation time, min | holding 31 |
| `sensor.ventilation_humidity_calculated_setpoint` | humidity setpoint calculated by the unit, % | input 11 |
| `sensor.ventilation_supply_fan_rpm` / `…_extract_fan_rpm` | fan speed, rpm (0 without tacho wiring) | input 108 / 109 |
| `sensor.ventilation_firmware_controller` / `…_firmware_panel` | firmware versions | input 200 / 201 |

## ESP device

| Entity ID (default) | Meaning |
|---|---|
| `switch.ventilation_status_led` | status LED on/off |
| `sensor.ventilation_wifi_signal` | WiFi signal, dBm |
| `sensor.ventilation_esphome_version` | ESPHome version |
| `button.ventilation_restart` | restart the ATOM |

## Tips

- Don't expose `climate.*_genvex` to voice assistants/LLMs unless you want them to be able to switch
  the ventilation off.
- A dashboard with level buttons: `select.select_option` on `select.*_genvex_speed_mode` with
  option `1`–`4`.
- Settings entities refresh about once a minute, measurements with every poll (~7 s).
