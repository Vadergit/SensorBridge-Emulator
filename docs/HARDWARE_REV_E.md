# SensorBridge Emulator – Hardwarekonzept Rev E

> **Optimierung Rev E.1:** [Konzept](HARDWARE_REV_E1.md) · [BOM](../hardware/BOM_REV_E1.csv). 8 statt 35 Relais als Kandidat; numerisches Idealmodell geprüft, AD5270-Strom/Leckstrom und TEMP-Bereich noch offen. Nicht bestellfreigegeben.

**10.12.2026 · Architektur- und Dimensionierungsentwurf · keine Fertigungsfreigabe**

Massgebend: [Spec Sheet](SPEC_SHEET.md), [Anforderungen](REQUIREMENTS.md), [Rev-E-Bauteilliste](../hardware/BOM_REV_E.csv). Rev C/D und deren BOM sind historische Entwürfe. Keine galvanische Trennung und kein DAC; keine aktive Spannungs-/Diodensimulation. Das Gerät bildet reale, vom SSC gespeiste Widerstandsnetzwerke nach.

## 1. System und Schnittstellen

- EXC+ / EXC−: SSC speist Brücke. USB speist ausschliesslich Steuerung, Digitalrheostaten, Messschaltung und Relais. Keine Verbindung von USB 5 V zu EXC+.
- SIG+ / SIG−: passive Brückenmittelpunkte. Druck, Offset, Span, TK0/TKE, Hysterese usw. über vier einstellbare Widerstände.
- Ein eigener, zweipolig trennbarer Parallelwiderstand liegt über EXC+/EXC−; bildet die vorgegebene temperaturabhängige **Gesamtimpedanz** nach.
- TEMP+ / TEMP−: unabhängiger, zweipolig trennbarer passiver Widerstand (Pt1000, NTC, PTC-Paste, optional Pt100). SSC liefert Messstrom/Spannung. Keine interne Verbindung zu EXC oder USB-GND über das Widerstandsnetz. Relaiskontakte ergeben einen frei anschliessbaren Widerstand, keine isolierte Versorgung/Datenbarriere.
- GND/SVSS: gemeinsamer, expliziter Bezug für die aktiven AD5270 und Messelektronik, nach SSC-Pinout. EXC− niemals automatisch an GND legen. Adapter kann weitere SSC-Referenzpins separat herausführen. Nicht alle SSC-Topologien ohne Isolation kompatibel.

```
                     EXC+
                       |
             +---------+---------+---- Kp ---- Rp ----+
             |                   |                   |
            R1                  R3                   |
             |                   |                   |
           SIG+                SIG−                  |
             |                   |                   |
            R2                  R4                   |
             |                   |                   |
             +---------+---------+-------------------+
                       |
                     EXC−

 TEMP+ ---- Kt ---- programmierbare Widerstandskette ---- TEMP−
```

Kp/Kt jeweils beide Anschlüsse trennen (symbolisch nur ein Kontakt dargestellt). Zusätzliche sichere Porttrennung des gesamten Brückennetzes bei ungültiger Versorgung vorgesehen; Kontaktfehler in Speise-/Signalleitungen berücksichtigen.

## 2. Brückenarme: symmetrische Vierstufen-Variante

Vorschlag für ersten Simulations-/Laborprototyp: vier identische Arme; je ein fester 100-kΩ-Präzisionswiderstand und vier parallele Stellzweige. Jeder Stellzweig enthält einen festen Serienwiderstand und einen AD5270-100k (1024 Positionen). 16 AD5270 für die Brücke. Mehr Kanäle als Rev C; erst nach Messung/Optimierung auf weniger reduzieren.

| Pro Arm | Serien-R | Rheostat | Leitwertspanne ideal | Grösster Codeschritt ideal |
|---|---:|---|---:|---:|
| Grund-R | 100 kΩ (fest, kein Serienzweig) | – | – | – |
| Grob | 3.3 kΩ | 100 kΩ | 293.34 µS | 8.710 µS |
| Mittel | 20 kΩ | 100 kΩ | 41.660 µS | 0.243 µS |
| Fein | 330 kΩ | 100 kΩ | 0.7042 µS | 0.0008965 µS |
| Ultra-Fein | 4.53 MΩ | 100 kΩ | 0.004763 µS | 0.000004759 µS |

Garm = 1/100k + Summe[1/(Rserie + 100k × Code/1024)]. Rarm = 1/Garm.
Idealbereich eines Arms: 2.730–32.710 kΩ bei allen Zweigen aktiv. Bei symmetrischer Brücke entspricht dies dem Eingangs-R. Jede feinere Stufe hat rechnerisch genügend Leitwertspanne für den grössten Schritt der darüberliegenden Stufe. Wiper, Toleranzen, parasitäre Leckströme, Temperatur und reale Codefehler nicht enthalten. 4.53-MΩ-Zweig besonders empfindlich auf Leckströme/PCB-Verschmutzung. Maximaler theoretischer Ultra-Fein-Schritt am symmetrischen 24-kΩ-Arbeitspunkt / 5 V: ca. 0.143 µV. Kein Genauigkeits- oder Rauschnachweis. Bei 1 V bzw. anderer Brückenimpedanz andere Schrittweite.

Für einen zentrierten gemeinsamen Modus und Vdiff = SIG+ − SIG−, q = Vdiff/Vexc:
R1=R4=Rb(1−q), R2=R3=Rb(1+q). Damit ist Rintern=Rb bei unbelasteten Ausgängen; die Brückenmittelpunkte liegen symmetrisch um Vexc/2. Bei ±1 V und 5 V (q=±0.2) sind für Rb=4–13 kΩ die Armwerte 3.2–15.6 kΩ nötig; bei Rb=20 kΩ 16–24 kΩ. Bei zusätzlichem Vollhub 4 mV/V q bis ca. 0.204, ebenfalls im idealen Armwertbereich. Kein Nachweis für alle Kombinationen, reale Last oder Rb=30 kΩ bei extremem Offset. Interne 4–30 kΩ sind ein symmetrisches Dimensionierungsziel.

## 3. Parallelzweig: eigener Temperaturkanal

Ein AD5270-100k + 4.42 kΩ in Serie + 7 schaltbare Serien-Feinwiderstände 1/2/4/8/16/32/64 Ω (0–127 Ω), jeweils durch Relaiskontakt überbrückbar. Ein eigener zweipoliger Trennkontakt Kp. Idealer Bereich 4.42–104.449 kΩ (1023/1024 des Rheostaten + 127 Ω); nominal grob 97.656 Ω, fein 1 Ω. Feinspanne > maximaler idealer Grobschritt. Wiper, Kontakt und Toleranz kalibrieren; 5 V / 4.42 kΩ ≈ 1.13 mA Worst-Case ohne Wiper, zulässigen code-/temperaturabhängigen Rheostatstrom prüfen. Alternative schaltbare Präzisionsdekade zulässig.

Ohne Kp: Rintern = Rges = 4–13 kΩ.
Mit Kp: Rintern z.B. 20 kΩ und Rp=Rintern×Rges/(Rintern−Rges) → 5–37.143 kΩ für Rges 4–13 kΩ.
Rges(T)=R25×[1+TK×10⁻⁶×(T−25)]. Bei R25=10 kΩ, +3000 ppm/K ergibt sich 8.05–13 kΩ bei −40…125 °C. Zulässiges R25 für vollständigen Temperaturbereich 4.969…10 kΩ. Rp wird aus der Zielgesamtimpedanz und der tatsächlichen internen Brücke berechnet, nicht direkt mit 3000 ppm/K verändert. Ändert Druck die interne Impedanz durch Quantisierung, Rp nachführen, ohne die Temperaturkennlinie wegzukompensieren. Kein stilles Clipping. Parallelzweig getrennt vom externen Temperaturkanal.

## 4. Externer passiver Temperaturwiderstand

Vorschlag: 23 binär gewichtete, in Reihe geschaltete Präzisionswiderstände 0.1 Ω × 2^n, n=0…22; jeder mit einem eigenen niederohmigen Relais-Bypass. Summe ideal 0–838'860.7 Ω, nutzbarer Zielbereich 50–500 kΩ. Die obersten Gewichte sind z.B. 104'857.6 / 209'715.2 / 419'430.4 Ω (als Kombination realer Präzisionswerte möglich). Die realen Gewichte werden vermessen und in der Firmware gespeichert. Kt trennt beide Anschlüsse. Keine AD5270 in diesem Pfad nötig. Keine Verbindung zu eigener Versorgung; Strom kommt vom SSC. Relaisauswahl, 23 Kontakte in Reihe, parasitäre Kapazität, Leckstrom, thermische EMK und Bypass-Kontaktwiderstand sind kritische Punkte; alternative überlappende Dekaden oder getrennte Nieder-/Hochohmmodule prüfen, falls 0.1 Ω nicht stabil erreichbar. 0.1 Ω ist nominelle Stellgranularität, nicht Genauigkeit.

Pt1000 IEC 60751: ca. 842.71 Ω bei −40 °C, 1097.35 Ω bei 25 °C, 1479.51 Ω bei 125 °C. Für ±0.1 °C ca. ±0.38 Ω Gesamtfehler nötig. NTC 10 kΩ/B3950: ca. 402 kΩ bei −40 °C, 359 Ω bei 125 °C. PTC-Pasten frei definierbar, R25/TK1/TK2 oder CSV/Messpunkte. Nicht alle R25/Beta-Profile liegen im vorgesehenen Hardwarebereich. Keine aktive Spannungsausgabe; externe Spannungsteiler nur durch SSC/Adapter gespeist.

## 5. Steuerung und Versorgung

ESP32-C3 SuperMini (1), USB-C 5 V, 3.3-V-Versorgung des Controllers. Gemeinsame Masse, kein Isolator/DC-DC-Isolationswandler. Für 1–5 V SSC-Speisung müssen **alle** AD5270-Analogpins jederzeit innerhalb ihrer Betriebsspannung liegen. AD5270 2.7–5.5 V single supply; USB 5 V direkt bietet keine garantierte Reserve. Nichtisolierter geregelter Analograil z.B. 5.2 V (Buck-Boost + Filter; genaue Auswahl nach Toleranz, Ripple, Startverhalten und max. 5.5 V). 3.3-V-SPI-Pegel VIH/VIL und MISO prüfen; Pegelwandler bei Bedarf. 17 Rheostaten gemeinsam auf SPI, separate Chip-Selects via Decoder (z.B. 2 × 74HC154, Enable beim Reset inaktiv; alternativ SPI-GPIO). ADC eigener CS. Relais via kaskadierte Treiber/Schieberegister (z.B. TPIC6B595, Freilauf/Spannungsbegrenzung nach Spule). Versorgung nach maximaler gleichzeitiger Spulenlast dimensionieren, ggf. bistabile Relais mit sicherer Rücksetzung. Keine SPI-/I²C-/Relaisaktivität während sensibler Messfenster; BLE/USB-Störungen untersuchen. USB-Masse/SSC-Masse-Schleifen und Rückspeisung prüfen; inkompatible Pinbelegung nicht verbinden. Default Ports offen, erst bei gültigen Rails/Settings schliessen; Hardware-Freigabe und Power-Fail prüfen.

## 6. Rückmessung / Eigenkalibrierung

1 × ADS1262 (32-Bit Delta-Sigma mit PGA, SPI) als Kandidat. Aufgaben: V(SIG+−SIG−), Vexc, optional beide Signalpotentiale und V über kalibrierten Strommess-Shunt. 2 × TMP117 über I²C: nahe Präzisions-R und Rheostaten. Physische Printtemperatur ist unabhängig von virtueller Sensortemperatur. ADC-PGA-Eingangsbereich/Common-Mode, Rauschen, Offset, Eingangsbelastung und Schutz prüfen; geeignete differenzielle Puffer/Teiler für Rail-nahe Eingangsmessung. 32 Bit bedeutet nicht 32 Bit nutzbare Genauigkeit. Messpfade abschaltbar, Referenzmessgerät und Kelvin-Testpads vorsehen. Für Strommessung z.B. 10-Ω-Referenzshunt mit Bypass nur in Kalibriermodus, Messung des tatsächlichen Vexc an der Brücke; Shunt verändert Speisebedingungen und ist im Normalbetrieb zu umgehen. Nicht als transparente Live-Strommessung versprechen. Externen Temperaturwiderstand und Einzelarme im getrennten Kalibriermodus mit Referenz-DMM vermessen; ADC alleine misst keinen Widerstand. Keine aktive Prüfeinspeisung in angeschlossenen SSC. Spätere automatische Korrektur aus gemessenen Code-/Temperaturtabellen; Sollwert nicht als Messwert ausgeben.

## 7. Bauteile und Abnahmeschritte

[Rev-E-BOM](../hardware/BOM_REV_E.csv): Funktionsliste, keine bestellfreigegebene Stückliste. Erst mathematische Simulation inkl. kombinierter Codes und Toleranzen, dann SPICE, dann einzelne Stellzweige und Relais-/Widerstandsleiter auf Testprint, danach kompletter Prototyp. Endprüfung: 4–13 kΩ mit/ohne Rp; alle relevanten Druck/Offset/Gain/Temperatur-Kombinationen; externe Kennlinien bei angeschlossenem SSC; Störverhalten, Kontaktwiderstände, Rauschen und Drift; sichere Zustände. Entscheidung 16 vs. weniger Brückenrheostaten erst nach Ergebnis.

Bauteilquellen: [AD5270](https://www.analog.com/en/products/ad5270.html), [ADS1262](https://www.ti.com/product/ADS1262), [TMP117](https://www.ti.com/product/TMP117). Datenblätter und Pinout im Schaltplan erneut abgleichen. Keine Fertigungsdaten, Firmware- oder Web-App-Implementierung in diesem Dokument.
