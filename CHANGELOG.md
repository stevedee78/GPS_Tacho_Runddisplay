# Changelog

## v1.0.4 – 12.12.2026

- Neutrale Benennung für das eigenständige Repository: Sketch-Dateiname, Kommentare, serielle Ausgabe, Startbild-Version und README ohne fahrzeugspezifische Bezeichnung
- Keine Änderung an Logik, Display-/Touch-Konfiguration oder GPS-Konfiguration gegenüber v1.0.3
- Kurzer Flash-Check der v1.0.4 auf der Zielhardware steht noch aus

## v1.0.3 – 10.12.2026

- Erster auf der Zielhardware (ESP32-2424S012C + ATGM336H) bestätigter Stand: „Läuft sehr gut“
- 4 Anzeige-Seiten mit Wisch- und Taster-Bedienung
- Trip/ODO-Persistenz im NVS, ODO-Edit nur über SAVE
- ATGM336H per CASIC auf 5 Hz (RMC 5 Hz + GGA 1 Hz), 1024-Byte-RX-Puffer
- Diagnosezeile im seriellen Monitor (Zeichen/s, Checksum-Fehler, Speed-Alter)
