# Montage und Kommissionierung Factory I/O — Automatisierung einer gesamten Montage-, Sortier- und Verpackungslinie (TIA Portal / FUP & SCL)

Ein umfassendes Industrieautomatisierungsprojekt für **Siemens TIA Portal** und **Factory I/O**. Das Projekt verbindet zwei parallele Montagelinien (**Blau** und **Grün**, umgesetzt in **FUP**) mit einer nachgeschalteten **Kommissionier- und Verpackungsanlage** (umgesetzt in **SCL**), in der fertige Baugruppen farblich sortiert und per Roboter in Stapelboxen verpackt werden.

## 📌 Projektübersicht
Das Gesamtsystem bildet einen vollständigen Produktionszyklus ab: von der Zuführung und mechanischen Bearbeitung der Rohteile in CNC-Fertigungszentren über die automatische Montage bis hin zur Farbsortierung und Verpackung in Transportboxen mit analoger Achspositionierung.

* **SPS:** Siemens SIMATIC S7-300 (`CPU 314C-2 DP`, `6ES7 314-6CH04-0AB0`)
* **Ein-/Ausgabebaugruppen:** Digitale und analoge Erweiterungsmodule (`DI`, `DO`, `AI`, `AO`)
* **Programmiersprachen:** 
  * **FUP (Funktionsplan)** — für die parallelen Montagelinien (`Montage`)
  * **SCL (Structured Control Language)** — für den Sortier- und Verpackungsbereich (`Kommissionierung`)
* **Systemressourcen:** Standard-Skalierungsbaustein `UNSCALE [FC106]` (Umwandlung von `REAL` in `INT` für die analogen X-/Z-Achsantriebe) sowie System-Timer `IEC_Timer` (`DB7`, `DB8`, `DB12`, `DB13`, `DB19`, `DB28`).
* **Entwicklungsumgebung:** Siemens TIA Portal
* **Simulation:** Factory I/O

---

## ⚙️ Systemarchitektur & Funktionsablauf

### Teil 1: Parallele Montagelinien (`Montage` — FUP)
Zwei identische Linien (**`Bearbeitung Blau`** und **`Bearbeitung Grün`**) arbeiten parallel und unabhängig voneinander:
1. **Zuführung (`FB1` / `FB8`):** Transport der Rohteile zu den Fertigungszentren.
2. **Mechanische Bearbeitung (`FB16` / `FB10`):** Bearbeitung von Ober- (`OT`) und Unterteilen (`UT`) (`FZ_3001` / `FZ_4001`).
3. **Sortierung (`FB4` / `FB11`):** Trennung von Ober- und Unterteilen mittels Farbsensoren und Schwenkarmen.
4. **Montage (`FB5` / `FB12`):** Zusammenbau beider Komponenten durch zweiachsige Pick-and-Place-Manipulatoren (`PAP3001` / `PAP4001`).
5. **Weitergabe (`FB6` / `FB13`):** Übergabe der montierten Baugruppen an die Kommissionierlinie.

---

### Teil 2: Kommissionierung & Verpackung (`Kommissionierung` — SCL)
Der Kommissionierbereich basiert auf Zustandsautomaten (`CASE`-Schrittketten) in **SCL** und wird über den globalen Datenbaustein **`100_DB_Kommissionierung [DB100]`** synchronisiert:

1. **Sicherheit & Not-Halt (`01_NotAus_STO [FC1]`):**
   * Überwachung des Not-Halt-Kreises (`S1_Not_Halt`) als drahtbruchsicherer Öffner (NC) und unverzügliche Abschaltung der Energiezufuhr (STO).
2. **Betriebsartensteuerung & Signalisierung (`02_AnlageEinAus [FB9]` / `DB29`):**
   * Auswertung von Hauptschalter (`S0_HS`), `START`-/`STOP`-Tastern, Meldesäule (Rot/Gelb/Grün) sowie einer 10-sekündigen optischen und akustischen Anfahrwarnung vor dem Anlagenstart.
3. **Farberkennung & Förderbandsteuerung (`03_Förderband [FB2]` / `DB30`):**
   * Zuführung und Verteilung der Bauteile über Rollenförderbänder (`TB5001–TB5010`), Pneumatik-Stopper (`STOP5001–STOP5005`) und den Rollensorter (`RS5001`).
   * **Farberkennung (`Schritt 200`):** Optische Farbsensoren (`B5012_Farbteil_BL`, `B5011_Farbteil_GN`) erkennen die Bauteilfarbe und leiten blaue Produkte auf die blaue Verpackungslinie (`Schritt 110`) sowie grüne Produkte auf die grüne Linie (`Schritt 210`).
4. **Roboter-Verpackungszellen (`04_Greifarm [FB3]` / `DB31` und `DB32`):**
   * Zwei Instanzen des Bausteins `FB3` steuern die Manipulatoren **`PAP5001`** (blauer Bereich) und **`PAP5002`** (grüner Bereich) mit analoger Sollwertvorgabe für die `X`- und `Z`-Achse über `UNSCALE [FC106]` (`%AW20–%AW26`).
   * **Schrittkette des Verpackungszyklus (`CASE` Schritte 0–9):**
     * **Schritt 0–1:** Warten auf eine leere Stapelbox (`xStapelBoxVorhanden`) und ein fertiges Produkt (`xProduktVorhanden`), Verfahren der `X`-Achse zur Aufnahmeposition (`4.0`).
     * **Schritt 2–3:** Absenken der `Z`-Achse (`10.0`) und Aktivieren des Vakuumgreifers (`xGA_Unterdruck`).
     * **Schritt 4–5:** Anheben der `Z`-Achse in die Grundstellung (`0.0`) und Verfahren der `X`-Achse zur Boxposition (`8.0`).
     * **Schritt 6–8:** Absenken der `Z`-Achse in die Box (`10.0`), Abschalten des Vakuums (Ablegen des Produkts) und Rückfahrt der `Z`-Achse nach oben.
     * **Schritt 9:** Fertigmeldung der befüllten Box (`xBoxFertig`) und Warten auf den Abtransport.

---

## 🏗 Programmstruktur in `Main [OB1]`
Der zyklische Organisationsbaustein `Main [OB1]` umfasst 18 Netzwerke:
* **Netzwerke 1–13:** Aufruf der Funktionsbausteine der parallelen Montagelinien (`Bearbeitung Blau` und `Bearbeitung Grün`).
* **Netzwerk 14:** Sicherheitsabfrage `01_NotAus_STO [FC1]`.
* **Netzwerk 15:** Energie- und Betriebsartensteuerung `02_AnlageEinAus [FB9]`.
* **Netzwerk 16:** Förderband- und Farbsortierlogik `03_Förderband [FB2]`.
* **Netzwerke 17–18:** Ansteuerung der beiden Verpackungs-Greifarme `04_Greifarm [FB3]` (`04_Greifarm_DB` und `04_Greifarm_DB_1`).

---

## 🔌 Vollständige Ein- und Ausgangsbelegung (I/O Mapping)

### 1. Bedienpult und Signalisierung (`Betriebsart`)

| **Adresse** | **Symbolischer Name** | **Datentyp** | **Beschreibung** |
|---|---|---|---|
| `%E0.0` | `S0_HS` | Bool | Hauptschalter (0 = Aus, 1 = Ein) |
| `%E0.1` | `S1_Not_Halt` | Bool | Not-Halt (Öffner / NC) |
| `%E0.2` | `S2_START` | Bool | Taster START (Schließer / NO) |
| `%E0.3` | `S3_STOP` | Bool | Taster STOP (Öffner / NC) |
| `%E1.7` | `Factory_IO_RUN` | Bool | Rückmeldung: Factory I/O Simulation läuft |
| `%A0.0–%A0.2` | `P1_MS_RT`, `P2_MS_GE`, `P3_MS_GN` | Bool | Meldesäule (Rot / Gelb / Grün) |
| `%A0.3–%A0.4` | `P10_START`, `P11_STOP` | Bool | Meldeleuchten in den Tastern START und STOP |
| `%A0.6–%A0.7` | `P12_Anfahrwarnung`, `P13_Sirene` | Bool | Rundumleuchte und akustische Sirene |

### 2. Parallele Montagelinien (`Montage`)

| **Bereich (Blau / Grün)** | **Signale** | **Funktion** |
|---|---|---|
| `%E2.0–%E4.1` / `%E6.0–%E8.1` | `B3001–B3018` / `B4001–B4018` | Optische Bandsensoren und Farbsensoren (`OT`/`UT`) |
| `%E4.2–%E4.5` / `%E8.2–%E8.5` | `B3030–B3041` / `B4030–B4041` | Endlagen für Klemmen und Heben der Positionierer `POS1`, `POS2` |
| `%E5.0–%E5.5` / `%E9.0–%E9.5` | `B3050–B3072` / `B4050–B4072` | Rückmeldungen der `PAP`-Roboter und CNC-Status (`Busy`, `Error`, `Tür_offen`) |
| `%EW20` / `%EW22` | `FZ_3001_Bearbeitungszeit` / `FZ_4001_Bearbeitungszeit` | Analogeingang Bearbeitungszeit (`INT`) |
| `%A2.0–%A2.7` / `%A5.0–%A5.7` | `TB3001–TB3008` / `TB4001–TB4008` | Antriebe der Transportbänder 1–8 |
| `%A3.0–%A3.5` / `%A6.0–%A6.5` | `FZ_3001_*`, `Sorter_Arm_3001_*` | Steuerung von Fertigungszentrum und Schwenkarm-Sortierer |
| `%A3.6–%A4.7` / `%A6.6–%A7.7` | `POS*`, `PAP*`, `STOP*`, `Emitter_*` | Positionierer, Montage-Manipulatoren, Stopper und Teile-Emitter |

### 3. Kommissionier- und Verpackungsbereich (`Kommissionierung`)

| **Adresse** | **Symbolischer Name** | **Datentyp** | **Funktion** |
|---|---|---|---|
| `%E10.0–%E11.1` | `B5001–B5010` | Bool | Optische Sensoren der Transportbänder `TB5001–TB5005` |
| `%E11.2–%E11.3` | `B5011_Farbteil_GN`, `B5012_Farbteil_BL` | Bool | Farbsensoren zur Bauteilerkennung (Grün / Blau) |
| `%E11.4–%E12.5` | `B5013–B5022` | Bool | Sensoren der Transportbänder `TB5006–TB5010` und Boxenerkennung |
| `%E13.0–%E13.5` | `B5030–B5032`, `B5040–B5042` | Bool | Rückmeldungen der Verpackungsroboter `PAP5001` und `PAP5002` |
| `%EW24–%EW30` | `TA_PAP1_Pos_X/Z`, `TA_PAP2_Pos_X/Z` | Int | Aktuelle analoge Ist-Koordinaten der X- und Z-Achsen |
| `%A8.0–%A9.1` | `TB5001–TB5010` | Bool | Antriebe der Rollenförderbänder im Kommissionierbereich |
| `%A9.2–%A9.6` | `STOP5001–STOP5005` | Bool | Pneumatische Stopper auf den Förderbändern |
| `%A10.0–%A10.5` | `PAP5001_*`, `PAP5002_*` | Bool | Digitale Steuerung und Vakuum der Greifarme 1 und 2 |
| `%A11.0–%A11.2` | `RS5001_V`, `RS5001_links`, `RS5001_rechts` | Bool | Antrieb und Drehrichtung des Rollensorters |
| `%A11.5–%A11.7` | `Emitter_1`, `Emitter_2`, `Emitter_3` | Bool | Emitter für Bauteile und leere Stapelboxen |
| `%AW20–%AW26` | `TA_PAP1_SetPoint_X/Z`, `TA_PAP2_SetPoint_X/Z` | Int | Analoge Sollwertvorgaben der X- und Z-Koordinaten |

---

## 🚀 Schnellstart
1. Öffnen Sie das Projekt `Montage_und_Kommissionierung_Factory_IO_FUP_SCL` im **Siemens TIA Portal**.
2. Laden Sie die Hardwarekonfiguration und alle Programmbausteine in **S7-PLCSIM** (oder auf eine reale `CPU 314C-2 DP`).
3. Starten Sie die Gesamtszene in **Factory I/O** und verbinden Sie den **Siemens S7-PLCSIM**-Treiber.
4. Schalten Sie den Hauptschalter (`S0_HS`) ein und betätigen Sie den Taster **`START`** (`S2_START`) — nach Ablauf der 10-sekündigen Anfahrwarnung nehmen beide Montagelinien sowie der Kommissionierbereich den Automatikbetrieb auf.

