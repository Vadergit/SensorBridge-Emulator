# Rev D – Erweiterung der Temperatursimulation (Entwurf)

> **Rev E (10.12.2026):** [Neues Hardwarekonzept](HARDWARE_REV_E.md) hat Vorrang. DAC und galvanische Trennung sind gestrichen. Historische Angaben zu diesen Baugruppen sind keine aktuellen Anforderungen. Externer TEMP-Widerstand ist unabhängig, passiv und zweipolig trennbar.

> **Aktualisierung 10.12.2026:** Historischer Rev-D.1-Entwurf; [Ziel-Datenblatt](SPEC_SHEET.md) und [Anforderungen](REQUIREMENTS.md) haben Vorrang. Der bisher gemeinsam genutzte 5.9–25.9-kΩ-Zweig reicht nicht aus: unabhängiger externer Pt1000-/NTC-/PTC-Pasten-Ausgang und eigener Parallelzweig für +3000 ppm/K der gesamten Brücke erforderlich. Keine Fertigungsfreigabe.

**Status: Konzept, nicht zur PCB-Fertigung freigegeben.** Bestehende Brücken- und Isolationsarchitektur bleibt erhalten. Die tatsächliche Hardware, Firmware und Pinbelegung sind noch zu validieren. Entwicklungsentwurf im Main-Branch; keine Hardwarefreigabe.

## Funktionsumfang

- Aus: Temperaturzweig vollständig getrennt; reine Druckbrücke.
- Brücken-PTC: bestehendes U9 (AD5270-20k) + RT1 (5.90k) parallel EXC+/EXC−, K1 schaltet beide Anschlüsse.
- Externer PTC/NTC: U9 + RT1 alternativ als unterer Zweig eines Spannungsteilers, mit Rtop vom zulässigen Sensor-Versorgungsanschluss zum TEMP-Knoten. Software wählt steigende/fallende Kennlinie. Separater externer TEMP/SGND-Anschluss; SGND nicht blind mit EXC− verbinden. 
- Externe Diode/Spannung: unabhängiger 16-Bit-DAC erzeugt eine temperaturabhängige Spannung am TEMP-Anschluss. Kein echter Halbleiterübergang und keine Emulation beliebiger Mehrstrom-Diodenmessverfahren.
- Hardwaretemperatur: zwei TMP117 zur Temperaturüberwachung und späteren Korrektur, unabhängig vom virtuellen Temperatur-Sollwert.

## Umschaltung

K1 (vorhandenes DPDT-Signalrelais) bleibt als vollständige zweipolige Trennung des U9/RT1-Netzes im Pfad. K2 (zusätzliches DPDT-Signalrelais, z.B. G6K-2F-Y DC5 vorbehaltlich Footprint-/Kontaktprüfung) wählt hinter K1 zwischen EXC+/EXC− und TEMP/SGND. In der externen Widerstandsstellung wird zusätzlich Rtop über einen separaten normalerweise offenen Kontakt K3 zugeschaltet. K4 (normalerweise offen, eigener Treiber) verbindet ausschliesslich im DAC-Modus den DAC-Ausgang mit TEMP. Rtop darf nie im Diodenmodus verbunden sein. Kontaktzahl und exakte Topologie bei Schaltplanerstellung prüfen.

```text
U9 + RT1 ---- K1 (beide Leitungen trennen) ---- K2 DPDT
                                                | BRIDGE: EXC+ / EXC−
                                                | EXT: TEMP / SGND
SVDD (separater Pin) ---- K3 NO ---- Rtop ---- TEMP
DAC output ---- Rprotect ---- K4 NO --------- TEMP
DAC ground --------------------------------- SGND (isolierte Analogdomäne)
```

Aus und Reset: K1/K3/K4 offen, K2 beliebig. Wechsel: K1/K3/K4 öffnen, Abfall und Prellen abwarten, K2 setzen, Sollwert programmieren, Spannungen prüfen, nur erforderliche Kontakte schliessen. Hardware-Pulldowns an Treibern, Watchdog und Versorgungsgültigkeit für Freigabe vorsehen. Nicht gleichzeitig zwei Betriebsarten verbinden. Bei SSC-Kommunikation über multifunktionalen TEMP-Pin alle TEMP-Pfade öffnen; Firmware allein darf keine unkontrollierte Verbindung beim Reset verursachen.

## Dimensionierungsvorschlag

U9 nominal 20k/1024 = 19.53 Ohm pro Code; RT1 5.90k. Vorhandener Bereich etwa 5.9–25.9k zuzüglich Wiper/Kontakt. Externer Teiler Vtemp = Vexc * Rbottom/(Rtop+Rbottom). Rtop zunächst 47k als bestückbare Option, nicht universell gültig: bei 3.3 V ergibt sich ca. 0.368–1.172 V, bei 2.4 V ca. 0.268–0.853 V. Je SSC, Erregung, AFE-Gain und Sollkennlinie zulässige Codes berechnen; nicht erreichbare Punkte melden, nicht als erreicht anzeigen. Rtop-Speisung und Bezugspotential gegen das reale SSC prüfen. Externe Widerstandsart und realer Strompfad sind getrennte Profile.

Diode: Kandidat TI DAC80501 mit interner Referenz, 1.25 V Full-Scale, SPI in isolierter Analogdomäne (separate Chip-Select-Leitung/Isolationskanal). Ideale Codebreite 19.07 µV. Beispielkennlinie (nur Modell) V(T)=0.650 V−0.002 V/K*(T−25 °C), ergibt 0.780 V bei −40 °C und 0.450 V bei 125 °C. Theoretische Temperaturschrittweite 0.0095 °C. Keine Genauigkeitszusage. Bei SSC mit Biasstrom muss Ausgang zuverlässig Strom aufnehmen; Quell-/Senkfähigkeit, Abschaltung, Schutz, Ausgangsstabilität und Spannungsabfall über Rprotect prüfen. Kandidat Rprotect=100 Ohm, dessen Spannungsabfall bei Biasstrom durch Rückmessung oder Kalibrierung berücksichtigen; keine alleinige Konfliktsicherung. Bei aktiver Spannungsquelle SSC-Bias vorzugsweise deaktivieren, sofern das jeweilige SSC das erlaubt. Ist eine Diode mit mehreren Biasströmen zu emulieren, genügt eine konstante DAC-Spannung nicht; gesondertes I-V-Modell erforderlich.

## Hardwaretemperatur

2× TMP117 (I²C, 3.3 V). S1 nahe R1–R4, S2 nahe U1–U9. Nicht bei ESP32, DC/DC oder Relais platzieren; Kupferkontakt/thermische Pfade berücksichtigen. Unterschiedliche I²C-Adressen (ADD0 GND bzw. V+), je 100 nF Abblockung, Pullups nach Buskapazität. Falls in der isolierten Analogdomäne, isolierten I²C-Bus und lokale Versorgung ergänzen; keine Überbrückung der Galvanik durch Sensorleitungen. Beide Temperaturen sind lokale PCB-Temperaturen, keine gesicherte Lufttemperatur. Optional externer Fühleranschluss für Luftmessung.

## Firmware/UI-Vertrag

- Profile: tempMode=off/bridge_ptc/external_ptc/external_ntc/external_diode; simulierte Temperatur, R25, TK, Beta, V25, dVdT, zulässige Sollspannung und Versorgung.
- Telemetrie: pcbBridgeTempC, pcbRheostatTempC, tempTargetC, tempVoltageMeasured (optional), tempResistanceMeasured (optional), activeMode, outputVerified, fault.
- Kein Erfolg ohne Rückmeldung; bei fehlender Messhardware klar als berechneter Sollwert kennzeichnen.
- Keine I²C/SPI-Aktivität oder Relaiswechsel während sensibler ADC-Messfenster; Temperaturwerte zwischen Messfenstern erfassen.
- Kalibrierung: externe Referenzmessung von Brückensignal, Brückenstrom, TEMP-Spannung bei definierten Sollwerten und realen PCB-Temperaturen. Korrekturkoeffizienten/Lookup mit Gültigkeitsbereich und Datum; keine Extrapolation als garantiert ausgeben.

## BOM-Ergänzungen (Kandidaten, nicht bestellfreigegeben)

| Teil | Anzahl | Hinweis |
|---|---:|---|
| TMP117 | 2 | SMD, Adressen und Platzierung |
| DAC80501 | 1 | 16 Bit, Referenz integriert |
| DPDT-Signalrelais | 1 | K2 |
| NO-Kontakte/Signalrelais | 2 | K3/K4, Treiber, Freilauf, Pulldown |
| Rtop 47k, Rprotect 100R | je 1 | Startwerte, zu validieren |
| I²C-Isolator / zusätzliche SPI-CS-Isolation | nach Bedarf | Isolationsbarriere erhalten |
| TEMP/SGND/SVDD-Stecker, Testpunkte | 1 Satz | TEMP, SGND, DAC, Versorgung |
| Abblockkondensatoren, Pullups, Treiber | nach Schaltplan | Pinout und Footprints verifizieren |

## Freigabekriterien vor Fertigung

Schaltplan und PCB-Pinmapping überprüfen; alle Relaiszustände und Ausfallfälle simulieren; Stromaufnahme und Rückspeisung bei ein-/ausgeschaltetem SSC und USB prüfen; SSC-Multiplexfunktion und Kommunikation prüfen; DAC mit tatsächlichen Biasströmen messen; Widerstandskurve über reale Versorgung vermessen; Sensoren und Drift bei mindestens drei Temperaturen charakterisieren. Erst danach Firmware-Ausgangstreiber, Hardwaretest und Fertigungsdaten freigeben. 

Öffentliche Bauteilquellen: https://www.analog.com/en/products/ad5270.html ; https://www.ti.com/product/DAC80501 ; https://www.ti.com/product/TMP117 .

## Herstellerübergreifender Bereich und Worst-Case (Ergänzung Rev D.1)

Der TEMP-Ausgang wird nicht auf typische Diodenspannungen beschränkt. Entwicklungsziel: schaltbarer DAC-Vollbereich nominal 0–2.5 V und Feinbereich 0–1.25 V (DAC80501 Referenz-/Gain-Konfiguration gemäss Datenblatt; tatsächliche Ausgangshübe, Last und Ausgang nahe 0 V zu prüfen). Ideale Schrittweite 38.15 µV bzw. 19.07 µV. Ein 2.5-V-Sollwert ist keine generelle Erlaubnis, diese Spannung an ein SSC anzulegen. Wenn zukünftige SSCs andere Bezugspotentiale oder grössere Bereiche benötigen, ist eine separate qualifizierte Ausgangsstufe erforderlich.

### Renesas ZSC31050 (vormals IDT/ZMDI)

Öffentliche Herstellerquelle: [Functional Description, Abschnitt 6.1, Tabellen 6.1–6.5](https://www.renesas.com/en/document/mah/zsc31050-functional-description), 18.06.2021. Externe Diode und Widerstandshalbbrücke werden unterstützt. IR_TEMP ist der Temperatureingang; IN3 dient bei der Widerstandsanwendung gemäss Abb. 6.1 als Bezug am unteren PTC-Anschluss. Adapter soll TEMP, TEMP_REF/IN3, SGND/VSS und Sensorversorgung/VDDA separat herausführen; Pinbelegung und Bezugspotential pro Modus prüfen, keine pauschale Verbindung mit EXC−. Bei 5 V VDDA reicht die Gesamtheit der dokumentierten Dioden-Gain-/Offset-Fenster von 0.05 bis 1.77 V (nicht ein einziges durchgehendes Fenster). Beispiel GT2/ZCT5: 0.35–0.80 V. Im Widerstandsmodus ist das Signal ratiometrisch; Beispiele GT3/ZCT0: 0–15.1 % VDDA und GT3/ZCT7: 19.2–34.8 % VDDA, bei 5 V entspricht letzteres 0.96–1.74 V. Hersteller verlangt Überprüfung der geschätzten Fenster in der realen Anwendung. Für Kalibrierung T1 (D9) im empfohlenen 12.5–87.5 % ADC-Fenster halten. Temperaturkanal, VDDA, GT, ZCT, ADC-Auflösung und Bezugsmodus müssen im SSC-Profil erfasst werden. Widerstandsmodus vorzugsweise tatsächlich passiv und ratiometrisch emulieren.

### Prüfmodi

- Normal: virtuelle Temperatur mit Kennlinie, SSC-Profil und Sollwertbegrenzung.
- Grenztest: Rohspannung in mV bzw. Widerstand in Ohm bzw. ratiometrischer Anteil; beide Enden des konfigurierten ADC-Fensters, Punkte knapp davor/danach, Sättigung und Rückkehr prüfen. Beispiel GT2/ZCT5: 0.35/0.80 V und 0.30/0.85 V als **vorläufige** Testpunkte bei 5 V, sofern absolute Pin-/Stromgrenzen geprüft sind.
- Fehlerzustände: Sensor offen (Relais ab), definierter strombegrenzter Low-/High-Fehlerpfad, optional Kurzschluss-Simulation nur nach Prüfung der zulässigen Ströme. Kein harter Kurzschluss gegen Versorgung, keine negativen Spannungen ohne explizit dafür qualifizierte Hardware.
- Drei Grenzen getrennt anzeigen: empfohlenes Kalibrierfenster, ADC-Nutz-/Sättigungsfenster, unveränderliche elektrische Schutzgrenze. Letztere kommt aus verifiziertem SSC-Profil und realer Versorgung, nicht aus der Benutzeroberfläche. Bei unbekanntem Profil Ausgang offen; bei Ausfall/Reset/Kommunikation Relais offen.
- Druck und Temperatur getrennt verstellen, kombinierte Eckpunkte und Fehler-Rückkehr mit Zeitstempel, Soll-/Istspannung, Roh-ADC, Fehlerbits loggen.
- DAC-Nachmessung und Stromüberwachung im Fehlerbetrieb als Pflicht für Hardwarefreigabe. Eine reine Spannungsquelle bildet keine universelle Dioden-I-V-Kennlinie nach.

### Widerstandsbereich erweitern

Der bestehende 5.9–25.9-kOhm-Zweig deckt bei 47 kOhm Rtop nur ca. 11.2–35.5 % der Versorgung ab; damit fehlt besonders der Bereich nahe Null. Für externe Widerstandssimulation sind deshalb getrennt schaltbare Rtop-Werte, ein nur im externen Modus verfügbarer RT1-Bypass (mit sicherer Serienbegrenzung) bzw. zusätzliche Widerstandsdekaden zu prüfen. Der bestehende Brücken-PTC bleibt unverändert. Schaltmatrix, Codebereiche, Wiperstrom, Toleranz, Leckstrom und Auflösung vor Fertigung simulieren und messen. Keine Behauptung einer lückenlosen Widerstandsabdeckung bis zur Validierung.

