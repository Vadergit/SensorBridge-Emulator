# SensorBridge Emulator – Technisches Ziel-Datenblatt

**Stand: 10.12.2026 | Entwicklungsanforderungen | Nicht zur Fertigung freigegeben**

Programmierbare elektrische Nachbildung ungetrimmter resistiver Drucksensoren für SSC-Entwicklung, Kalibrierung, Diagnose und Grenztests. Keine reale Druck- oder Temperaturerzeugung.

## 1. Druck- und Brückenemulation

| Merkmal | Zielspezifikation |
|---|---|
| Gesamtimpedanz EXC+ / EXC− | **4–13 kΩ, mit und ohne zugeschalteten Parallelwiderstand, jeweils über den gesamten Einstellbereich** |
| Topologie | Vier programmierbare Widerstandsarme; separater programmierbarer Parallelzweig über EXC+/EXC−, vollständig trennbar |
| Brückenspeisung | 1–5 V (Ziel; SSC-spezifische elektrische Grenzen beachten) |
| Druck | 0–100 % FS; frei definierbarer Messbereich, bar, mbar, Pa, kPa, MPa, psi |
| Empfindlichkeit | 1–4 mV/V |
| Nullpunkt | Positiv/negativ, Ziel bis ±1 V bei 5 V; nicht für alle Kombinationen garantiert |
| Sensormodell | Gain, TK0, TKE, Temperaturterme 2. Ordnung, Nichtlinearität, Hysterese, Drift, Kriechen |
| Software-Stellschritte | 0.001 % FS, 0.001 °C, Offset 1 µV |
| Analoger Signalstellschritt | Ziel ≤1 µV, ambitioniert 0.1 µV; noch nicht nachgewiesen |

## 2. Temperatursimulation

| Merkmal | Zielspezifikation |
|---|---|
| Virtuelle Temperatur | **−40 bis +125 °C** |
| Temperatur über Brückenimpedanz | TK frei programmierbar; Standard **+3000 ppm/K bezogen auf die gesamte Eingangsimpedanz**, nicht allein auf den Parallelwiderstand |
| Parallelzweig | Vollständig zu-/abschaltbar; Sollwert automatisch berechnen |
| Externer Temperaturabgriff | Eigenständiger, möglichst potentialfreier Widerstandsausgang; unabhängig von Drucksignal und Brückenimpedanz |
| Pflichtprofile extern | Pt1000 (IEC 60751), NTC (R25/Beta, optional Steinhart-Hart), PTC-Dickschichtpaste (R25/TK1/TK2 und individuelle Kennlinien) |
| Weitere Profile | Pt100 optional; Rohwiderstand, eigene Messpunkte/CSV |
| Externer Widerstandsbereich | Vorschlag 50 Ω–500 kΩ; mehrbereichig, nicht jedes beliebige NTC-Profil abgedeckt |
| Pt1000-Stellschritt | Ziel ≤0.1 Ω |
| Externe Temperaturgenauigkeit | Vorschlag ±0.1 °C; separat nachzuweisen, nicht aus Stellschritt ableitbar |
| Aktive Spannungsausgabe / DAC | **Nein – gestrichen.** Rein resistive Nachbildung; keine Diodenspannungssimulation. |
| Anschlüsse | EXC+, EXC−, SIG+, SIG−, TEMP+, TEMP−, expliziter GND/SVSS-Bezug; SSC-Adapter separat |

## 3. Berechnung der Gesamtbrücke

Rges(T) = R25 × [1 + TK × 10⁻⁶ × (T − 25 °C)]

Rges = Rintern ∥ Rparallel

Rparallel = Rintern × Rges / (Rintern − Rges), nur für 0 < Rges < Rintern.

Beispiel: R25 = 10 kΩ, TK = +3000 ppm/K, Rintern konstant 20 kΩ.

| Temperatur | Rges | Rparallel |
|---:|---:|---:|
| −40 °C | 8.050 kΩ | 13.473 kΩ |
| 0 °C | 9.250 kΩ | 17.209 kΩ |
| 25 °C | 10.000 kΩ | 20.000 kΩ |
| 75 °C | 11.500 kΩ | 27.059 kΩ |
| 125 °C | 13.000 kΩ | 37.143 kΩ |

Der Parallelzweig benötigt eine nichtlineare Sollkennlinie, um die lineare Gesamtkennlinie zu erzeugen. Bei +3000 ppm/K über −40 bis +125 °C ist R25 auf 4/0.805 bis 13/1.3 kΩ (ca. **4.969–10.000 kΩ**) beschränkt, wenn Rges stets 4–13 kΩ bleiben soll. Ein einzelner statischer Sollwert ist dagegen im ganzen Bereich 4–13 kΩ einstellbar. Keine unbemerkte Begrenzung oder Verfälschung der Kennlinie.

## 4. Hardwarearchitektur (Dimensionierungsvorschläge, keine Freigabe)

| Bereich | Vorschlag |
|---|---|
| Interne Wheatstone-Brücke | ca. 4–30 kΩ |
| Separater Parallelzweig | ca. 4.5–100 kΩ; bei Rintern = 20 kΩ für Rges = 4–13 kΩ genau 5–37.143 kΩ nötig |
| Stellnetzwerke | Präzisionswiderstände, AD5270 oder alternative mehrstufige Netzwerke; Grob/Mittel/Fein neu dimensionieren |
| Externer Temperaturwiderstand | Eigenes mehrbereichiges Netzwerk, unabhängig vom Brücken-Parallelzweig |
| Aktive Spannungsausgabe | Nicht vorgesehen |
| PCB-Temperatur | 2 × TMP117 zur Eigenüberwachung und späteren Korrektur |
| Rückmessung | Spannung, Strom, Widerstand; kalibrierte Soll-/Ist-Verifikation |
| Steuerung | ESP32-C3, BLE, Web-App; gemeinsame Masse, **keine galvanische Trennung** |
| Schutz | Sichere Relaiszustände bei Reset, SSC-spezifische Grenzwerte, keine SPI-Störungen während Messfenstern |

## 5. Software und Abnahme

Sensorprofile, Druck-/Temperaturkennlinien, Eckpunkte, JSON/CSV, Soll-/Ist-Anzeige, automatische Stellwertberechnung, Diagnose, geplante Anbindung an SSC-Kalibriersoftware (ELMOS E703.11, Renesas ZSC31050 und weitere). Druck, Offset, Signalhub und externe Temperatur sollen möglichst unabhängig einstellbar sein; physikalisch nicht erreichbare Kombinationen klar melden.

Siehe [Anforderungen und Abnahmekriterien](REQUIREMENTS.md), [Hardwarekonzept Rev E](HARDWARE_REV_E.md) und [Rev-E-Bauteilliste](../hardware/BOM_REV_E.csv).

**Status:** Mathematische Web-Simulation vorhanden; BLE-Prototyp. Analoge Hardware, Auflösung, Genauigkeit, Widerstandsbereiche und kombinierte Betriebspunkte nicht verifiziert. Schaltplan, SPICE, Prototyp und Kalibrierung erforderlich. Ältere Schaltungswerte in [Rev C](CONCEPT.md) und [Rev D.1](TEMPERATURE_HARDWARE_REV_D.md) sind historische Entwürfe, keine Erfüllungsnachweise.
