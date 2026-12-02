[README.md](https://github.com/user-attachments/files/35739591/README.md)
# Fit in… Scots – interaktive Zusatzübungen

Begleit-App zum Selbstlernlehrgang **„Fit in… Scots“** (25 Lektionen, A1 bis C2) von Ulrich Schmalz.
Jede Lektion im PDF hat einen QR-Code, der direkt zur passenden Seite dieser App führt.

**Live:** https://ulrichschmalz-cloud.github.io/fit-in-scots/

## Was die App bietet

Pro Lektion gibt es sieben Reiter. Für gelöste Übungen sammelt man Shortbread 🍪 als Punkte.

| Reiter | Übung |
|---|---|
| 🃏 Wirds | Vokabelkarten mit Sprachausgabe |
| ❓ Quiz | Vokabelquiz (Multiple Choice) |
| ✏️ Lücken | Lückentext; Schreibvarianten (A / Ah, wad / wid …) werden anerkannt |
| 🎧 Lugs | Hördiktat mit Wortvergleich |
| 🧩 Sentences | Satzbau |
| 📖 Text | Lektionstext Satz für Satz zum Mithören (bei Burns und Barbour auch die Verse) |
| 🎬 Kultur | Kulturtext, Link zu Original-Videos, Kultur-Quiz |

Dazu kommen die Hörteile der drei Klausuren (`#E1` Übungsklausur, `#E2` Zwischenklausur, `#E3` Abschlussklausur). Jeder Abschnitt lässt sich dort höchstens zweimal abspielen.

## Stimmen und Sprechtempo

Alle Wörter, Sätze, Lektionstexte und Klausur-Hörteile liegen als fertige Hördateien im Ordner `audio/` (821 MP3-Dateien, ca. 13 MB). Sie wurden mit den neuronalen Piper-Stimmen **„Alba“** (Sprecherin aus Edinburgh) und **„VCTK“** (schottische und nordirische Sprecherinnen und Sprecher) erzeugt. In Dialogen hat jede Figur eine eigene Stimme. Die Stimmen sprechen Scots mit schottischem Akzent; Aufnahmen von Scots-Muttersprachlern im natürlichen Gespräch sind über die Original-Videos im Reiter „Kultur“ verlinkt.

Das Grundtempo hängt vom Niveau ab und lässt sich mit einem Regler anpassen; die Tonhöhe bleibt dabei unverändert:

| A1 | A2 | B1 | B2 | C1 | C2 |
|---|---|---|---|---|---|
| 0,85× | 0,90× | 0,95× | 1,00× | 1,05× | 1,10× |

Nur wenn eine Hördatei nicht geladen werden kann, springt die Computerstimme des Browsers ein (mit Scots-Aussprachehilfe).

**Quellen und Lizenzen der Stimmen:** Piper (Michael Hansen / rhasspy, MIT-Lizenz); Stimmmodelle „en_GB-alba-medium“ und „en_GB-vctk-medium“, trainiert auf den Datensätzen *Alba* (https://datashare.ed.ac.uk/handle/10283/3270) und *CSTR VCTK Corpus* (https://datashare.ed.ac.uk/handle/10283/3443) der University of Edinburgh, jeweils CC BY 4.0.

## Direktlinks (für QR-Codes)

- Lektion: `#L01` … `#L25`
- Ein bestimmter Reiter: `#L07-luki`, `#L07-dict`, `#L07-zdania`, `#L07-text`, `#L07-kult`, `#L07-quiz`
- Klausuren: `#E1`, `#E2`, `#E3`

## Datenschutz

- Alles steckt in `index.html` und dem Ordner `audio/`: keine Tracker, keine Cookies und keine externen Schriften oder Bibliotheken.
- Den Lernfortschritt speichert nur der eigene Browser (`localStorage`).
- Die Videos öffnen sich erst nach einem Klick, und zwar auf YouTube.

## Veröffentlichen mit GitHub Pages

1. Neues öffentliches Repository `fit-in-scots` anlegen.
2. `index.html`, `README.md` und den kompletten Ordner `audio/` hochladen (am einfachsten per Drag-and-drop des entpackten ZIP-Inhalts) – die Datei muss genau **`index.html`** heißen, sonst führen die QR-Codes ins Leere.
3. **Settings → Pages → Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`.
4. Nach ein bis zwei Minuten ist die App unter der Adresse oben erreichbar, und die QR-Codes im PDF funktionieren.

---
© Ulrich Schmalz · Lehrgang „Fit in… Scots“
