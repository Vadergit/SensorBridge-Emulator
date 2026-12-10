# Anforderungen und Abnahmekriterien – SensorBridge Emulator

Stand 10.12.2026. Massgebende Zielspezifikation: [SPEC_SHEET.md](SPEC_SHEET.md). Die nachfolgenden Anforderungen ersetzen widersprechende Zielwerte älterer Hardwareentwürfe. Keine Änderung oder Freigabe der vorhandenen Schaltung.

## Verbindliche Funktionsanforderungen

| ID | Anforderung | Abnahme |
|---|---|---|
| BR-01 | Gesamtimpedanz 4–13 kΩ ohne Parallelzweig | EXC-Eingangswiderstand bei 4, 6, 8, 10, 13 kΩ sowie Zwischenwerten vermessen; vollständige Abdeckung nachweisen |
| BR-02 | Gesamtimpedanz 4–13 kΩ mit aktivem Parallelzweig | Dieselbe Prüfung bei geschlossenem Parallelpfad; nicht nur mit abgetrenntem Zweig |
| BR-03 | Separat programmierbarer, vollständig trennbarer Parallelwiderstand | Widerstandscodes, Relaiszustände, Leckstrom, Reset und Zuschaltung überprüfen |
| BR-04 | Offset, Span und Gesamtimpedanz gemeinsam einstellen | Mehrdimensionale Sollwertmatrix mit 1/2/4 mV/V, mehreren Impedanzen und Offsets, Druck 0/50/100 % FS; nicht erreichbare Kombinationen melden |
| TH-01 | Virtuelle Temperatur −40 bis +125 °C | Sollwertgrenzen und Zwischenpunkte prüfen |
| TH-02 | Standard-TK +3000 ppm/K bezieht sich auf Rges inklusive Parallelzweig; frei programmierbar | Bei R25 = 10 kΩ die Werte 8.05/10/13 kΩ bei −40/25/125 °C nachweisen; zusätzlich Zwischenpunkte, R25 nahe 4.969 kΩ und weitere TK prüfen |
| TH-03 | Unzulässige Temperaturprofile erkennen, keine stille Sättigung | R25 = 4 bzw. 13 kΩ bei +3000 ppm/K über vollen Temperaturbereich als unzulässig melden; statische Sollwerte weiterhin zulassen |
| TH-04 | Externer Temperaturabgriff unabhängig von Brücken-Parallelzweig | Drucksignal und Gesamtimpedanz bei Änderung des externen Widerstands vermessen; beide Temperaturpfade auch gleichzeitig nutzbar, sofern SSC-Profil erlaubt |
| TH-05 | Externe Pt1000-, NTC- und PTC-Pasten-Profile | Pt1000-Normkennlinie, NTC R25/Beta, PTC R25/TK1/TK2 sowie eigene Messpunkt-/CSV-Kennlinien prüfen; Pt100 optional |
| TH-06 | Externe Rohwiderstandsvorgabe, vollständig trennbar; kein DAC | Widerstandsbereich, Messstrom, Bezugspotential, Trennung und sichere Umschaltung verifizieren |
| SW-01 | Automatische Stellwertberechnung für Rges, Drucksignal und Temperatur | Berechnete Sollwerte von bestätigten Istwerten trennen; nicht erreichbare Kombinationen begründen |
| SW-02 | Sensorprofile, Import/Export, Kennlinien, Eckpunkte, Diagnose | Reproduzierbare Profile und dokumentierte Prüfläufe |
| HW-01 | SSC-gespeiste Brücke, nicht galvanisch getrennte Steuerung, sichere Schutzgrenzen | Start, Reset, USB/BLE-Verlust, Versorgung aus/ein, SSC-Multiplexbetrieb, Rückspeisung, Leckstrom und Schutz testen |
| HW-02 | Rückmessung und reale PCB-Temperaturüberwachung | Kalibrierte Referenzmessung von Spannung, Strom, Widerstand und PCB-Temperatur; Soll/Ist-Abweichung protokollieren |

## Dimensionierungs- und Leistungsziele (noch zu validieren)

- Interne Brücke ca. 4–30 kΩ, Parallelzweig ca. 4.5–100 kΩ. Als Nachweis der prinzipiellen Machbarkeit: bei 20 kΩ intern deckt ein Parallelzweig von 5–37.143 kΩ die Gesamtimpedanz 4–13 kΩ ab. Diese Rechnung ersetzt keine Prüfung von Offset, Common-Mode, Signalauflösung oder Bauteiltoleranzen.
- Externes unabhängiges Widerstandsnetzwerk: Vorschlag 50 Ω–500 kΩ, überlappende Bereiche, ≤0.1 Ω Stellschritt im Pt1000-Bereich, Ziel ±0.1 °C. Nicht abgedeckte Kennlinien vor Aktivierung melden.
- Analoger Signalstellschritt ≤1 µV, ambitioniert 0.1 µV; Auflösung, absolute Genauigkeit, Wiederholbarkeit, Rauschen und Drift getrennt messen.
- Versorgung 1–5 V und Offset bis ±1 V bei 5 V als Entwicklungsziele. Nicht alle Kombinationen sind elektrisch zulässig.
- Kein DAC, keine aktive Temperaturspannung, keine galvanische Trennung. Gemeinsamer Bezug nur nach SSC-Pinout; EXC− nicht pauschal mit GND verbinden. Siehe [Rev E](HARDWARE_REV_E.md).

## Umsetzung und Freigabegates

1. Schaltung neu dimensionieren; SPICE-Matrix für Gesamtimpedanz, Offset, Span, Common-Mode, Parallelzweig und Versorgung.
2. Externen Widerstandsausgang unabhängig auslegen, Bereiche und Fehlerzustände prüfen.
3. Schutz-, Masse-/Versorgungs-, Relais- und Pinoutprüfung; erst danach PCB-Prototyp.
4. Firmware-Stellwertabbildung, BLE-Protokoll, Rückmessung und UI erweitern; ältere Profile eindeutig migrieren (TK des Parallelzweigs ist nicht TK der Gesamtbrücke).
5. Kalibrieren und Testmatrix ausführen; reale Messdaten und Toleranzen dokumentieren. Noch offene Akzeptanztoleranzen vor formeller Freigabe festlegen.

Bestehende Softwaremodelle und Hardwareentwürfe sind **nicht** automatisch konform mit dieser Spezifikation. Keine Fertigungsfreigabe.
