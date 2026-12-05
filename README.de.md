# Genvex-Optima-250-Lüftung in Home Assistant über das Wandpanel (ESPHome, ohne Löten)

Kurzfassung. Ausführlich mit Schaltbild, Teileliste und Fehlersuche: [README.md](README.md) (Englisch).

Lüftungsanlagen mit **Genvex-Optima-250-Steuerung** (z. B. **Alpha Innotec LG 317 TB**, auch Genvex
und Nibe ERS) haben im **Wandpanel „Optima Design“** bereits eine RS485-Schnittstelle (Klemmen `C1`
Gnd, `C2` −B, `C3` +A). Auf der Hauptplatine (ES 960C) sind die Modbus-Pads dagegen nicht bestückt.
Im Panel-Kabel liegen vier ungenutzte Adern. Drei davon führen den Bus zum Lüftungsgerät, wo ein
**M5Stack ATOM Lite mit Atomic RS485 Base** (≈ 20 €) per ESPHome mit Home Assistant spricht.

![Schaltbild](docs/wiring.svg)

**Welche Anlagen?** Die Steuerung stammt von **Genvex** (Dänemark), die Geräte gibt es auch unter
anderen Marken. Entscheidend ist nicht die Marke, sondern Steuerung und Panel: Wandpanel **Optima Design**
(ES 950) mit Klemmen **`C1`–`C4`**, Service-Menü mit **Punkt 30 und 31**, Hauptplatine **ES 960**.
Getestet: **Alpha Innotec LG 317 TB**. Wahrscheinlich, aber ungetestet: andere Alpha-Innotec-LG-Geräte
mit diesem Panel, Genvex-Geräte mit Optima 250, Nibe-Geräte mit Genvex-Steuerung. Andere
Optima-Generationen und andere Hersteller (Dantherm, Nilan, Zehnder …) passen nicht. Tabelle im
[README.md](README.md#compatibility).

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

**Entitäten:** vollständige Liste mit IDs und Bedeutung in [docs/entities.md](docs/entities.md) (Englisch).

**Handbuch:** Genvex [„Modbus Communication Optima 250, Design Panel SW 3.1“](https://github.com/heinekmadsen/esphome_components/blob/1.0.4-stable/components/genvexv2/Betjeningsvejledning_Modbus_Communication_OPT250_V3.1_20.11.14_EN.pdf) (Englisch, PDF), mit Klemmenbelegung des Panels, Menü 30/31 und allen Registern.

**Stolperstein:** Der Aufkleber der RS485 Base („RX:22 TX:19“) stimmt, die M5Stack-Doku nicht.
Richtig ist **TX = G19, RX = G22**.

Getestet an einer Anlage (Steuerung FW 1.7, Panel FW 3.7). Arbeiten an der Lüftung nur spannungsfrei,
auf eigene Verantwortung.
