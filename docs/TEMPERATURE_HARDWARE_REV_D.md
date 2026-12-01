# Rev D – Erweiterung der Temperatursimulation (Entwurf)

**Status: Konzept, nicht zur PCB-Fertigung freigegeben.** Bestehende Brücken- und Isolationsarchitektur bleibt erhalten. Die tatsächliche Hardware, Firmware und Pinbelegung sind noch zu validieren. Kein Main-Merge.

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
