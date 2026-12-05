# Genvex Optima 250 ventilation in Home Assistant via the wall panel (ESPHome, no soldering)

Connect a heat recovery ventilation unit with **Genvex Optima 250** controls to Home Assistant over
Modbus RTU, using the RS485 port that is **already built into the Optima Design wall panel**. An
ESP32 (M5Stack ATOM Lite + Atomic RS485 Base, about 20 €) sits next to the unit and talks to the panel
over spare cores of the existing panel cable. No soldering, no new cable.

🇩🇪 Kurzfassung auf Deutsch: [README.de.md](README.de.md)

Tested on an **Alpha Innotec LG 317 TB** (main board Genvex ES 960C, panel Optima Design ES 950,
controller firmware 1.7, panel firmware 3.7). See [Compatibility](#compatibility) for other brands.

![Wiring](docs/wiring.svg)

## Why the panel and not the main board?

Existing guides connect a MAX485 to the Modbus pads on the main board. On the ES 960C those pads are
**not populated**, you would have to solder a driver chip. The Genvex manual [*“Modbus Communication
Optima 250, Design Panel SW 3.1”*](https://github.com/heinekmadsen/esphome_components/blob/1.0.4-stable/components/genvexv2/Betjeningsvejledning_Modbus_Communication_OPT250_V3.1_20.11.14_EN.pdf) (20.11.2014, p. 3–5) shows that Modbus lives in the **wall panel**:
the panel has an RS485 driver (TI SN65HVD3082E) on terminals `C1` (Gnd), `C2` (−B), `C3` (+A), with a
150 Ω termination available by bridging `C3`–`C4`. It only has to be switched on in the service menu.

The panel is wired to the unit with an 8-core cable, of which only four cores (21–24) are used. The
other four are spare at both ends in our installation, so three of them carry the bus back to the
unit, where the ESP sits.

## What you get in Home Assistant

From the upstream package [`heinekmadsen/esphome_components`](https://github.com/heinekmadsen/esphome_components)
(`genvexv2/optima250.yaml`):

- temperatures T1 supply, T3 outdoor (before heat exchanger), T4 exhaust, T7 extract, T2 panel
- humidity, supply/extract fan %, bypass %, alarm, heat recovery efficiency
- fan level select (Off, 1–4), timer, climate entity, level speeds and bypass settings as numbers

Added by this configuration:

- **read-only diagnostics** for service menu settings the package does not read: filter change
  interval, frost protection, control mode, humidity control, preheat/reheat, T2 adjustment, firmware
  versions, fan RPM (see [docs/registers.md](docs/registers.md))

Full list with entity IDs and what each one means: **[docs/entities.md](docs/entities.md)**.
- **status LED** on the ATOM: colour = Modbus state, blinking = no WiFi (switchable in HA)
- 5 s polling, so a level change from HA or the panel shows up within ~7 s

## Compatibility

The controls come from **Genvex** (Denmark). Genvex builds ventilation units under its own name and
supplies other brands, so the same electronics show up under different labels. What matters is the
**controller and wall panel**, not the brand on the unit:

| Brand | Models | Status |
|---|---|---|
| **Alpha Innotec** | LG 317 TB | ✅ tested (this guide) |
| Alpha Innotec | other LG units with the Optima Design panel | likely, untested |
| **Genvex** | units with Optima 250 controls | likely (the upstream package is written for these), untested with the panel method |
| **Nibe** | units with Genvex Optima 250 controls | reported in the community, untested |

**How to tell if yours fits** (all four should be true):

1. The wall panel says **Optima Design** (type label ES 950 on the back).
2. The panel's terminal block has **`C1`–`C4`** next to `21`–`24`.
3. The panel's service menu has **items 30 and 31** (Modbus mode and address).
4. The main board in the unit is a Genvex **ES 960** (sticker on the board).

**Not covered:** other Genvex controllers (e.g. newer Optima generations) have different register maps
or a different Modbus port, and the upstream package has no files for them. Units from other
manufacturers (Dantherm, Nilan, Zehnder, …) use their own controls.

If you get it working on another model, please open an issue with brand, model and firmware versions
so the table can grow.

## Shopping list

| # | Part | Approx. price | Notes |
|---|---|---|---|
| 1 | **M5Stack ATOM Lite** (SKU **C008**) | 8–10 € | ESP32 with USB-C and RGB LED |
| 2 | **M5Stack Atomic RS485 Base** (SKU **A131**) | 8–12 € | SP3485, automatic direction control, screw terminals `B A DC24V G`, no termination. The ATOM plugs on top |
| 3 | USB power supply (5 V, ≥ 1 A) | 5–10 € | some USB-C (PD) chargers do not power simple devices; a **USB-A charger** is safest |
| 4 | USB-A to USB-C cable, long enough to reach a socket | 3–5 € | must be a data/power cable, not a broken one (ours was) |
| | **Total** | **≈ 20–35 €** | |

Both M5Stack parts are available from the M5Stack shop and the usual maker shops/marketplaces;
search for the SKU. No cable is needed if your panel cable has spare cores (see installation step 2).

Tools and small parts: small flat screwdriver, multimeter for the continuity check, something to
insulate the unused core (heat shrink, insulating tape or a lever terminal), optionally a cable tie
or double-sided tape to fix the ATOM inside or next to the unit.

## Installation

1. **Flash the ATOM** on your computer with ESPHome:
   ```sh
   cd esphome
   cp secrets.yaml.example secrets.yaml   # fill in WiFi, API key, passwords
   esphome run genvex-optima250.yaml
   ```
   Later updates go over WiFi.
2. **Switch off the ventilation unit** (mains!). Check continuity of the spare cores between panel and
   unit. In our cable they followed DIN 47100: white/pink/grey/brown used (21–24), **green, yellow,
   blue, red spare**. Your colours may differ; what matters is that each core lands on the same
   function at both ends.
3. **Wall panel:** pull the panel off its wall base and connect `C1` ← blue, `C2` ← yellow,
   `C3` ← green. Leave `C4` empty.
4. **At the unit:** connect to the RS485 base: **B** ← yellow, **A** ← green, **G** ← blue.
   **Leave `DC 24V` unconnected.** Insulate the red spare core.
5. **Power the unit on**, then in the panel's service menu set **item 30 = 2** (Modbus on, 19200 baud,
   USB of the panel off) and **item 31 = 1** (address). Format 8E1 is fixed.
6. **Power the ATOM** from its own USB supply. Do not use a socket that is switched together with the
   ventilation unit (e.g. by a fireplace pressure switch), otherwise you lose monitoring exactly when
   it matters.
7. Home Assistant discovers the ESPHome device; add it with the API encryption key.

The LED turns green within a few seconds once the unit answers.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| LED off | no power: try another USB cable or charger |
| LED red, log shows `Stop waiting for response` | in this order: TX/RX swapped (substitutions `tx_pin`/`rx_pin`), A/B swapped, panel items 30/31 not set, then bridge `C3`–`C4` |
| LED blinks | no WiFi (Modbus still works) |

Pin gotcha: the sticker on the Atomic RS485 Base says **`RX:22 TX:19`**, the M5Stack documentation
says TX = G22, RX = G19. With our unit only **TX = G19, RX = G22** worked (default in this config).

A cable mistake we made: the base's terminals read `B A DC24V G` from the left. Putting −B on
`DC 24V` by accident did no harm, but of course no communication.

## Notes on the upstream entities

Some names in the upstream package do not match the Genvex manual:

| Entity (upstream name) | Actually (service menu) |
|---|---|
| Genvex Bypass Open Max Temp | item 21 “Bypass max” (1.0–10.0) |
| Genvex Bypass Close on Low Inlet Temp (Diff From Target Temp) | item 29 “End bypass at low fresh air (T3) below … °C” |
| Genvex On/Off Possible On K1 | item 28 “Stop unit” |
| Genvex humidity fan control | raw value: 100 = 0 %, 97 = −3 % (0 = −100 %, 200 = +100 %) |

The number entities write to the unit. Change service settings only if you know what they do.

## Safety and disclaimer

The ventilation unit runs on mains voltage. Switch it off before opening anything. Work on your own
risk; this is a private project, not affiliated with Genvex, Alpha Innotec, Nibe or M5Stack. Tested on
one installation only, please report what works on yours.

## Manuals

- **Genvex: Modbus Communication Optima 250, Design Panel SW 3.1** (20.11.2014, English): wiring of
  the panel's RS485 terminals, service menu items 30/31, complete register map.
  [PDF in the upstream repo](https://github.com/heinekmadsen/esphome_components/blob/1.0.4-stable/components/genvexv2/Betjeningsvejledning_Modbus_Communication_OPT250_V3.1_20.11.14_EN.pdf)
- **Genvex: Optima 250 DESIGN user manual** (panel operation, service menu):
  [third-party mirror on manuals.online](https://manuals.online/genvex/control-panel/optima-250-design/user-manual/1bm70). Ask your dealer or the manufacturer for the
  original; Alpha Innotec ships the same panel with its LG units.

## Credits

- [heinekmadsen/esphome_components](https://github.com/heinekmadsen/esphome_components): the
  `genvexv2` component and package this builds on
- [HA community thread: Genvex / Nibe / Alpha Innotec via Modbus](https://community.home-assistant.io/t/ventilation-system-genvex-nibe-alpha-innotec-via-modbus/422566)
- [ESPHome devices: Genvex / Nibe / Alpha Innotec](https://devices.esphome.io/devices/Genvex-Nibe-AlphaInnotec-heat-recovery-ventilation)

## License

MIT, see [LICENSE](LICENSE). The upstream package is referenced, not included.
