# MioForma – Vorlagen und Formatstandard

Alle neuen Arbeitsprodukte werden nach diesem Standard im Repository abgelegt. Ziel ist, dass jedes Ergebnis reproduzierbar, versionierbar und ohne proprietäre Spezialsoftware prüfbar bleibt.

## Verbindliche Formate

| Arbeitsprodukt | Format | Ablage / Dateiname |
|---|---|---|
| Produktbrief / Produktdefinition | Markdown (`.md`) | `mioforma/products/<produkt-slug>/product-brief.md` |
| 3D-Quelldatei | Blender (`.blend`) | `mioforma/products/<produkt-slug>/3d/source.blend` |
| 3D-Skript / parametrische Erzeugung | Python für Blender (`.py`) | `mioforma/products/<produkt-slug>/3d/source.py` |
| Druck-/Fertigungsdatei | 3MF (`.3mf`) als bevorzugtes Format; STL (`.stl`) zusätzlich für maximale Kompatibilität | `mioforma/products/<produkt-slug>/manufacturing/` |
| Vorschau / Render | PNG (`.png`) | `mioforma/products/<produkt-slug>/preview/` |
| Produktfoto / Shopbild | WebP (`.webp`) für Web; PNG nur für Transparenz oder verlustfreie Master | `mioforma/products/<produkt-slug>/media/` |
| Produkttext / Shop-Listing | Markdown (`.md`) | `mioforma/products/<produkt-slug>/listing.md` |
| Qualitäts- und Druckprotokoll | Markdown (`.md`) plus CSV (`.csv`) für Messreihen | `mioforma/products/<produkt-slug>/quality/` |
| Verpackungs-/Beilegertext | Markdown (`.md`), Druckvorlage als PDF (`.pdf`) | `mioforma/products/<produkt-slug>/packaging/` |
| Aufgaben-/Projektstatus | JSON (`.json`) | Dashboard-Export; keine Kundendaten |
| Entscheidungen / Prozessdokumentation | Markdown (`.md`) | `mioforma/docs/` |

## Regeln
- Quelldateien niemals durch Exporte ersetzen: `.blend`/`.py` bleiben erhalten, STL/3MF sind abgeleitete Fertigungsdateien.
- 3MF ist das bevorzugte Druckformat, weil Geometrie und slicerbezogene Informationen gemeinsam transportiert werden können. STL wird als kompatible Austauschdatei ergänzt.
- Jede Produktversion erhält eine Versionsnummer und ein Änderungsdatum im Produktbrief.
- Binärdateien nur dort einchecken, wo sie für die Zusammenarbeit oder Reproduktion gebraucht werden; große Render-/Druckserien nicht ungeordnet im Repo ablegen.
- Keine echten Kundendaten, privaten Fotos oder personenbezogenen Auftragsdaten in Vorlagen oder Beispieldateien speichern.
- Dateinamen: kleingeschrieben, ASCII, Bindestriche statt Leerzeichen; sprechende Produktordner.
- Vor physischer Druckerverfügbarkeit (bis einschließlich 23.12.2026) werden nur digitale Artefakte erstellt. Physische Drucktests beginnen frühestens am 24.12.2026.

## Produktordner anlegen
Einen neuen Produktordner aus den Dateien in diesem Verzeichnis kopieren und den Platzhalter `<produkt-slug>` ersetzen.
