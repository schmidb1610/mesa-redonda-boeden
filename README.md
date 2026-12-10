# Böden rund um die Mesa Redonda

Eine statische Website zu offenen Bodendaten aus Villaverde del Río bei Sevilla (Spanien):
33 Bodenprofile im 3D-Gelände, dazu geführte Tour, Karte, Tabelle, Graphen sowie Methoden und
Quellen, auf Deutsch und Englisch.

- **Website:** <https://schmidb1610.github.io/mesa-redonda-boeden/>
- **Autor:** Ben Schmidt, Masterstudium Physische Geographie, Universität Tübingen
- **Stand:** Dezember 2026

*English:* A static website on open soil data from Mesa Redonda near Seville, Spain: 33 soil
profiles in a 3D terrain plus a guided tour, map, table and charts. Final project of the course
“AI-supported Coding with GitHub Copilot” (University of Tübingen, 2026), built with AI tools as
described below. The site switches between German and English.

## Anlass

Die Website ist mein Abschlussprojekt im Kurs „AI-supported Coding with GitHub Copilot“ an der
Universität Tübingen (2026). Im Kurs ging es darum, Software mit KI-Werkzeugen zu entwickeln und
die Ergebnisse dabei selbst zu prüfen. Begonnen hat das Projekt mit einem Dashboard zu einem
erfundenen Datensatz; für eine räumliche Darstellung bin ich auf einen echten, offen lizenzierten
Datensatz umgestiegen. Die Vorstufen sind nicht Teil dieses Repos.

## Mein Anteil und KI-Nutzung

Die Website ist mit KI-Werkzeugen entstanden: Den Code haben überwiegend die Werkzeuge
geschrieben. Ich habe Ziele und Anforderungen vorgegeben, die Ergebnisse geprüft und entschieden.

| Werkzeug | Wofür |
|---|---|
| Claude Code (Anthropic) | Umsetzung von Code, Skripten und Dokumentation, Prüfung gegen die Quellen |
| Claude Design (Anthropic) | Gestaltungsentwürfe |
| Perplexity | Prompt für die Datensatzsuche |
| GitHub Copilot | nachträgliche Prüfung des Codes vor der Veröffentlichung (Dezember 2026); an der Entstehung nicht beteiligt |

Die Lage der Bodenprofile habe ich in QGIS kontrolliert. Sachaussagen und Kennzahlen wurden in
einer eigenen Prüfsitzung gegen die Originalquellen und Daten nachgerechnet. Die Bodendaten
stammen nicht von mir, sondern von Rentschler, Rau & Scholten (2024), siehe unten.

## Lokal starten

Die Seite braucht keine Installation und keine Internetverbindung, aber einen Webserver, weil sie
ihre Daten nachlädt. Ein Doppelklick auf `index.html` genügt deshalb nicht. Im Ordner dieses Repos:

```bash
python3 -m http.server 8000
```

Danach <http://localhost:8000> öffnen und den Server mit `Ctrl + C` beenden. Das 3D-Gelände
braucht einen Browser mit WebGL 2.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `index.html` | leitet zum 3D-Gelände weiter |
| `startseite_3d/` | 3D-Gelände mit Einstieg und Bodenprofilen (three.js) |
| `startseite_3d/daten/` | Höhenraster, Texturen, Kacheln, OpenStreetMap-Auszug, Profile |
| `startseite_3d/schrift/` | Schrift Geist und Geist Mono mit Lizenztexten |
| `startseite_3d/lib/` | three.js 0.186.1 mit Lizenz, Herkunft und Prüfsummen in `HERKUNFT.md` |
| `website/` | Daten-Website: Übersicht, Tour, Karte, Tabelle, Graphen, Methoden und Quellen; technische Beschreibung in `website/README.md` |
| `website/data/` | Bodendaten und abgeleitete Höhen |
| `website/lib/` | Plotly.js 4.1.2 und Papa Parse 5.7.0 mit Lizenzen, Herkunft in `HERKUNFT.md` |
| `LICENSE` | MIT-Lizenz für den Code |
| `.nojekyll` | GitHub Pages liefert die Dateien unverändert aus |

Statisches HTML, CSS und JavaScript ohne Build-Schritt. Alle Dateien liegen im Repo; die Seite
fragt keine fremden Server an.

## Datenquellen

- **Bodendaten:** Rentschler, T., Rau, K., & Scholten, T. (2024). *Soil quality data from Mesa
  Redonda at Villaverde del Río (ES-SE), field campaign 2023-03* (Version 1.0.0) [Data set].
  University of Tübingen. <https://doi.org/10.57754/FDAT.cmgnm-1ra17>
- **Laborwerte Lora del Río:** `website/data/laborchemie.tsv` enthält zusätzlich 93 Proben aus
  Rentschler et al. (2021), <https://doi.org/10.1594/PANGAEA.938522>. Die Website zeigt sie nicht.
- **Geländemodell:** Instituto Geográfico Nacional, *Modelo Digital del Terreno MDT02, 2ª
  cobertura*. Obra derivada de MDT02-cob2 2015-2021 CC-BY 4.0 scne.es
- **Karte:** Gewässer, Straßen, Bahn und Ortsnamen © OpenStreetMap-Mitwirkende.

Alle Quellen und die Literatur stehen auf der Website unter „Methoden und Quellen“.

## Lizenzen

| Bestandteil | Lizenz |
|---|---|
| Code dieses Repos (ohne `lib/` und Schrift) | MIT (`LICENSE`) |
| Bodendaten in `website/data/` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); unveränderte Kopien, nur umbenannt |
| `website/data/hoehe_dgm.csv`, Höhenraster, Texturen und Kacheln | abgeleitet aus MDT02, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); gemittelt, Schummerung und Höhenfarben berechnet |
| `startseite_3d/daten/osm.json`, eingebrannte Wasserflächen der Texturen | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), © OpenStreetMap-Mitwirkende |
| three.js, Plotly.js, Papa Parse (`lib/`) | MIT, Lizenztexte in den `lib/`-Ordnern |
| Schrift Geist, Geist Mono | SIL OFL 1.1, Lizenztexte in `startseite_3d/schrift/` |
| Farben: Scientific Colour Maps (Crameri) | MIT |

## Bekannte Grenzen

- **Daten:** 33 Profile, beprobt im März 2023; große Teile des Gebiets sind Privatland und
  wurden nicht beprobt. Die meisten Werte sind Modellvorhersagen aus Mittelinfrarot-Spektren,
  Laborwerte gibt es nur für einen Teil der Proben.
- **Qualitätsindex:** Die Quellen beschreiben ihn unterschiedlich; welche Fassung gilt, ist nicht
  eindeutig (Einzelheiten auf der Website unter „Methoden und Quellen“).
- **Technik:** Das 3D-Gelände braucht WebGL 2; ohne WebGL erscheint ein Hinweis mit Link zur Daten-Website. Auf kleinen Bildschirmen ist das Bedienfeld
  ausgeblendet, die Tour zeigt dort Standbilder. Die Bodenprofile im 3D-Gelände sind nicht per
  Tastatur oder Screenreader erreichbar; dieselben Daten stehen in Karte und Tabelle.

## Kontakt und Datenschutz

Kontakt und Datenschutzerklärung stehen auf der Website unter „Methoden und Quellen“
(`website/index.html#info/kontakt`).
