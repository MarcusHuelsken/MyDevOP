# MioForma – Vorlagen und Dateiformate

Diese Vorlagen sind der verbindliche Startstandard für Projekt-Arbeitsergebnisse (Work Products). Jede Vorlage wird bei Bedarf kopiert und im passenden Fachordner ausgefüllt.

## Formatstandard

| Arbeitsergebnis | Primärformat | Austausch-/Vorschauformat | Ablage |
|---|---|---|---|
| Projektauftrag / Strategie / Geschäftsmodell | Markdown (.md) | PDF | `docs/strategy/` |
| Produktbrief / Produktanforderung | Markdown (.md) | PDF | `products/<produkt>/` |
| Prozess- und Systemdiagramme | Draw.io (.drawio) | SVG oder PNG | `architecture/` |
| Test- und Qualitätsprotokolle | Markdown (.md) | CSV für Messwerte | `quality/` |
| Entscheidungen / Risiken | Markdown (.md) | – | `docs/management/` |
| Kosten- und Preiskalkulation | CSV (.csv), später XLSX | PDF/CSV | `finance/` |
| Marketing-Briefing / Produkttexte | Markdown (.md) | PDF / WebP-Bilder | `marketing/` |
| Logo und Vektorgrafiken | SVG | PNG (Web), PDF (Druck) | `brand/` |
| Web-Dashboard / Shop-Prototyp | HTML, CSS, JavaScript | – | `site/` bzw. `shop/` |
| 3D-Quelldateien | natives CAD-/Sculpting-Format | STL (Druck), 3MF (Druckprojekt), STEP (Austausch) | `products/<produkt>/3d/` |

## Regeln
- Editierbare Quelldatei immer mit ablegen; PDF/PNG/SVG sind Veröffentlichungs- oder Vorschauformate.
- Dateinamen: `YYYY-MM-DD_thema_vNN.ext` oder kurze, stabile Produktnamen.
- Keine Kundenfotos, Namen, Adressen oder Bestelldaten im öffentlichen Repository.
- Kundenspezifische 3D-Dateien nur mit Einwilligung und in zugriffsgeschützter Ablage speichern.
- Messwerte mit Einheit, Datum, Drucker-/Materialprofil und Version dokumentieren.
- Eine Vorlage kopieren, nicht direkt als Arbeitsdatei überschreiben.

## Vorlagen
- [Projektauftrag](project-charter.md)
- [Produktbrief](product-brief.md)
- [Entscheidungslog](decision-log.md)
- [Testprotokoll](test-protocol.md)
- [Kalkulation (CSV)](cost-model.csv)
- [Marketing-Briefing](marketing-brief.md)
- [Prozessdiagramm (Draw.io)](workflow.drawio)
