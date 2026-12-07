# MioForma – Launch-Projekt

Vorbereitung eines kleinen, personalisierten 3D-Druck-E-Commerce-Angebots. Ziel ist ein kontrollierter Soft Launch ab 15. Januar 2027 – sofern Produktqualität, Kosten, Recht und Bestellprozess validiert sind.

## Grundprinzip
- Erst validieren, dann skalieren.
- Schlank starten: 1–3 Kernprodukte, begrenzte Bestellmenge, niedrige Fixkosten.
- Kundennutzen und Produktqualität vor Automatisierung.
- Kundenfotos und personenbezogene Daten niemals im öffentlichen Repository speichern.

## Dashboard
- Live-Dashboard: https://marcushuelsken.github.io/MyDevOP/
- Quellcode: [dashboard/index.html](dashboard/index.html)
- Veröffentlichte Seite: [site/index.html](site/index.html)
- Änderungen am Quellcode werden über GitHub Actions nach Pages veröffentlicht.

## Zeitplan
- 07.–13.12.2026: Konzept, Zielgruppe, Startprodukte und Marke.
- 14.–23.12.2026: Vorbereitung ohne Drucker (Software, Prozess, Shop-Anforderungen, Recht, Verpackung, Inhalte).
- 24.–31.12.2026: Drucker entgegennehmen, aufbauen, kalibrieren und erste Prototypen herstellen.
- 01.–07.01.2027: Produktvalidierung, Messwerte, Stückkosten und Produktbilder.
- 08.–14.01.2027: Shop- und Bestelltests, Lieferfähigkeit, Launch-Gate.
- Ab 15.01.2027: bedingter Soft Launch mit begrenzter Bestellmenge.

## Arbeitsergebnisse und Formate
Verbindliche Formatregeln und Vorlagen liegen in [templates/README.md](templates/README.md). Grundsätzlich werden editierbare Quelldateien aufbewahrt:
- Texte und Spezifikationen: Markdown (.md), bei Bedarf PDF.
- Diagramme: Draw.io (.drawio), Export SVG/PNG.
- Kalkulationen/Messdaten: CSV, bei Bedarf XLSX.
- Logo/Vektorgrafiken: SVG, Webgrafiken PNG/WebP.
- Web-App: HTML/CSS/JavaScript.
- 3D: native Quelldatei plus STL/3MF; STEP, sofern für den Austausch sinnvoll.

## Repository-Struktur
- `dashboard/`: editierbare Dashboard-Quelle
- `site/`: veröffentlichte GitHub-Pages-Dateien
- `templates/`: Vorlagen und Formatstandard
- `docs/`: Strategie, Entscheidungen und Dokumentation
- `products/`: Produktdefinitionen und 3D-Modelle
- `quality/`: Testprotokolle und Qualitätsnachweise
- `finance/`: Kosten- und Preiskalkulation

## Datenschutz
Dieses Repository ist öffentlich. Keine echten Kundenfotos, Bestelldaten, Adressen oder vertraulichen Geschäftsinformationen hier ablegen. Dafür später einen privaten, zugriffsgeschützten Speicher einrichten.
