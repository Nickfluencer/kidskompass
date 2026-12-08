# Kidskompass – Kinderausflüge Stuttgart

Zeigt Familien in Stuttgart, was sie mit Kindern (0–10 Jahre) heute und in den nächsten Tagen unternehmen können, mit Fokus auf besondere Termine.

## Was liegt wo

| Datei | Inhalt | Wer ändert sie |
|---|---|---|
| `index.html` | Die Seite (Aussehen und Logik) | nur nach Freigabe durch Nicolas |
| `daten/termine.json` | Besondere Termine der nächsten Wochen, dazu Radar und Schema | täglich die geplanten Aufgaben |
| `daten/orte.json` | Feste Orte: Spielplätze, Indoor-Orte, Familiencafés | bei neuen Orten |

Quellen, Regelwerk und Berichte liegen im privaten Repository `kidskompass-intern`.

## Wie die Seite funktioniert

1. Der Browser lädt `index.html`.
2. Die Seite lädt zuerst `daten/orte.json`, dann `daten/termine.json`.
3. Aus beiden berechnet sie im Browser die Top 3 und die Liste. Es gibt keinen Server, der rechnet.

Veröffentlicht wird über GitHub Pages: Jede Änderung auf `main` ist nach etwa einer Minute online.
