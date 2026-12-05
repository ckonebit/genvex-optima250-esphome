# Genvex-Optima-250-Lüftung in Home Assistant über das Wandpanel (ESPHome, ohne Löten)

Kurzfassung. Ausführlich mit Schaltbild, Teileliste und Fehlersuche: [README.md](README.md) (Englisch).

Lüftungsanlagen mit **Genvex-Optima-250-Steuerung** (z. B. **Alpha Innotec LG 317 TB**, auch Genvex
und Nibe ERS) haben im **Wandpanel „Optima Design“** bereits eine RS485-Schnittstelle (Klemmen `C1`
Gnd, `C2` −B, `C3` +A). Auf der Hauptplatine (ES 960C) sind die Modbus-Pads dagegen nicht bestückt.
Im Panel-Kabel liegen vier ungenutzte Adern. Drei davon führen den Bus zum Lüftungsgerät, wo ein
**M5Stack ATOM Lite mit Atomic RS485 Base** (≈ 20 €) per ESPHome mit Home Assistant spricht.

![Schaltbild](docs/wiring.svg)

**Einkaufsliste (≈ 20–35 €):** M5Stack **ATOM Lite** (SKU C008, 8–10 €), M5Stack **Atomic RS485 Base**
(SKU A131, 8–12 €), USB-Netzteil 5 V (am sichersten USB-A, 5–10 €), Kabel USB-A auf USB-C (3–5 €).
Werkzeug: kleiner Schlitzschraubendreher, Multimeter (Durchgang prüfen), Schrumpfschlauch oder Klemme
für die ungenutzte Ader. Ein neues Kabel braucht es nicht, wenn im Panel-Kabel freie Adern liegen.

**Kurz:**

1. ATOM mit `esphome/genvex-optima250.yaml` flashen (`secrets.yaml` aus der Vorlage anlegen).
2. Lüftung spannungsfrei, Durchgang der freien Adern prüfen.
3. Panel: `C1` blau, `C2` gelb, `C3` grün. Base: **B** gelb, **A** grün, **G** blau, **DC 24V frei**.
4. Panel-Service-Menü: **Punkt 30 = 2** (Modbus 19200 Baud), **Punkt 31 = 1** (Adresse).
5. ATOM per eigenem USB-Netzteil versorgen, in HA hinzufügen. LED grün = Modbus läuft.

**Stolperstein:** Der Aufkleber der RS485 Base („RX:22 TX:19“) stimmt, die M5Stack-Doku nicht.
Richtig ist **TX = G19, RX = G22**.

Getestet an einer Anlage (Steuerung FW 1.7, Panel FW 3.7). Arbeiten an der Lüftung nur spannungsfrei,
auf eigene Verantwortung.
