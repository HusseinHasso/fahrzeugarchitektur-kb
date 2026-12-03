# Fahrzeugarchitektur-Wissensbasis

Generische Referenzarchitekturen für 191 Fahrzeugarten (124 Blattartikel, 67 Übersichten), je Artikel als
Fließtext mit Modellblock (Elemente, Funktionen, Flüsse) nach Schema 2.3, mit Varianten, Klärungsfragen und Anforderungsthemen für Vorschläge und Rückfragen beim Verfeinern von Architekturen und Anforderungen.

**Stand 2026-12-03:** Alle 191 Artikel haben den Status `geprueft`; `validate` meldet 0 Fehler und 0 Warnungen.
Überblick über Schema, Qualitätssicherung und Nutzung: [`Ueberblick_Schema_2.3.md`](Ueberblick_Schema_2.3.md).

| Gruppe | Artikel |
|---|---|
| Landfahrzeuge | 83 |
| Wasserfahrzeuge | 41 |
| Luftfahrzeuge | 32 |
| Raumfahrzeuge | 25 |
| Mehrraum- und Hybridfahrzeuge | 10 |

Umfang: 1.459 Quellen, 4.991 begründete Absätze, 12.943 Elemente, 4.864 Funktionen, 5.819 Flüsse,
1.282 Varianten, 2.681 Klärungsfragen, 2.001 Anforderungsthemen.

## Verzeichnisse

- `kb/artikel/`: die 191 Artikel (`A-0001.json` … `A-0191.json`)
- `kb/reviews/`: Review je Artikel mit Befunden, Belegstichprobe und Nachprüfung
- `kb/glossar_vorgaben.json`: gemeinsame Hauptsystem- und Funktionsnamen, nach jeder Welle fortgeschrieben
- `kb/`: außerdem Manifest, Inventar, Änderungsprotokoll (`aenderungen.json`) und Laufprotokoll (`protokoll.jsonl`)
- `laeufe/2026-11-24/eingabe/`: Eingaben des Gesamtlaufs (Inventareinträge, Glossarausgaben je Gruppe)
- `leitfaden/`: Leitfaden 2.4, Arbeitsauftrag, Referenzartikel Lkw, Schema, Recherchegliederung
- `tools/kb_tool.py`: Werkzeug für Planung, Glossarausgabe, Validierung, Status und Statistik
- `probelaeufe/probelauf2/`: Probelauf 2 vom 2026-11-24 (Pkw und ROV mit Sonnet und Opus), unverändert

## Werkzeug

```bash
python3 tools/kb_tool.py plan kb
python3 tools/kb_tool.py glossar kb --gruppe Landfahrzeuge
python3 tools/kb_tool.py validate kb --nur A-0001
python3 tools/kb_tool.py stats kb
```

`validate` braucht das Python-Paket `jsonschema`.

## Hinweise

- Bundesrecht von gesetze-im-internet.de war aus der Laufumgebung nicht abrufbar. Der Wortlaut wurde über einen
  Spiegel (buzer.de, dejure.org) geprüft; als Beleg steht die amtliche Quelle, der Spiegel ist im Review vermerkt.
- Einige Übersichten sind trotz nicht vollständig bestätigter Belegstichprobe `geprueft`, weil das Review keinen
  Befund der Schwere „hoch“ ergab; das Laufprotokoll vermerkt dies.
- Offene Inventarfragen und Glossarhinweise stehen in den Artikeln unter `offene_punkte`.
