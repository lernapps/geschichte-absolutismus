---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Der Staat bin ich: Absolutismus“ (Geschichte, Strang `geschichte/fruehe-neuzeit`), Deutsch und Englisch.

## Curriculum

Geschichte, Sekundarstufe I, Jahrgangsstufe nur intern (7-8), keine Klassenstufe in Texten. Orientierung: Lernlandkarte Geschichte
(https://lernapps.net/apps/map/geschichte.json) und die Lehrpläne HE, BY, NW (aus der Recherche des Epics lernapps/apps#546).

## Competencies

Kapitel `sonnenkoenig` (Der Sonnenkönig und sein Hof):
- `absolutismus`: Ich kann am Beispiel Ludwigs XIV. erklären, was Absolutismus ist. (Seite `absolutismus`)
- `versailles-und-hof`: Ich kann erklären, wie das Schloss Versailles und das Leben am Hof die Macht des Königs zeigen sollten. (Seite `versailles`)
- `absolutismus-in-deutschland`: Ich kann an einem Beispiel aus meiner Region zeigen, wie deutsche Fürsten Ludwig XIV. nachahmten. (Seite `fuersten-in-deutschland`)
Kapitel `staat-und-wirtschaft`:
- `merkantilismus`: Ich kann erklären, wie der Staat die Wirtschaft lenkte. (Seite `merkantilismus`)
- `moderner-staat`: Ich kann erklären, wie Beamte, Steuern und ein stehendes Heer den modernen Staat vorbereiteten. (Seite `moderner-staat`)
Wiederholungsseiten (`wiederholung`, recap): nur Kapitel 1 für `herrschaftsformen`.

## Content structure

Jede Seite: Ziel in einem Satz (Leitfrage), Abschnitte `einstieg`, `material`, `schaubild` (Sonne), `uebung`. Kapitel 1 beginnt mit Zeitstrahl (G-01) auf der Wiederholungsseite, Kapitel 2 auf der Seite `merkantilismus`. Eine Komponente wird bei der ersten Nutzung kurz eingeführt (was man sieht, was man bedienen kann); spätere Seiten nennen nur die Aufgabe. Letzte Seite jedes Kapitels endet mit Urteil und Gegenwartsbezug.

## Terminology

„du“. Fachwörter beim ersten Vorkommen auf jeder Seite kurz erklärt und im Glossar (je Begriff einmal). Englisch: plain English, „you“. Keine Zahl in den Optionen von `ordering`. Echte Menschen sprechen nur mit Worten aus Quellen; „erfunden“ oder „echt“ markieren. „L'État, c'est moi“ gilt als nicht belegt.

## Exercise patterns

Eine Übung zielt nur auf einen Fehler, den die Seite davor erklärt hat; sie steht deshalb nach der Erklärung.

Quelle und Kontext (`quote` plus Kärtchen als `table`, danach `single-choice`); Zuordnen (`matching`); Abläufe (`ordering`); Urteilen (`true-false`, `multiple-choice`). Jede Rückmeldung sagt warum, verrät die Lösung nicht.

## Figures

| Komponente | Eingeführt auf | Bedienung | Begriffe | Beschriftungen |
| --- | --- | --- | --- | --- |
| `ZeitstrahlAnzeige` (G-01, `src/components/`) | `wiederholung` | Nur ansehen; der „Ausschnitt“ wird auf `merkantilismus` erklärt | Zeitstrahl, Balken, Zeitalter, Ausschnitt / timeline, bar, ages, close-up | „Maßstab: große Zeitleiste“; keine Marken früherer Apps (`frueher` bleibt leer) |
| `SchaubildAnzeige` (G-03, Form `sonne`) | `absolutismus` | Nur ansehen; breit: Sonne mit Pfeilen, schmal: Kästen untereinander; Pfeile immer auch als Sätze | Schaubild, Sonne, Pfeil / diagram, sun, arrow | Titel „Schaubild: Die … Sonne …“; Zeichenerklärung: Menschen im Land (grün), Amt (blau), Gruppe mit Vorrechten (orange, gestrichelt), Herrscher (violett) |
| Bild mit Nummern (`labelled-figure`) | `versailles` | Nur ansehen; Nummern stehen in der Liste darunter | Nummer / number | Ziffer und kurzer Name |

Der Schaubild-Titel beginnt nie mit neuen Wörtern für dasselbe. Gleiche Kästen tragen überall denselben Namen, dieselbe zweite Zeile (höchstens etwa 17 Zeichen) und dieselbe Art. Reihenfolge in `kaesten` (im Uhrzeigersinn ab oben): Amt, dann Heer, Kaiser oder Wirtschaft, dann Adel, Hof oder Stände, zuletzt Untertanen. Die Sonne wächst: Minister, Adel, Untertanen (`absolutismus`); Hof statt Adel (`versailles`); Colbert, Wirtschaft (`merkantilismus`); Beamte, Heer (`moderner-staat`). `fuersten-in-deutschland` zeigt eine kleine Sonne mit Fürst, Kaiser und Landständen.

- Originalbilder (gemeinfrei, Nachweis aus `vorgaben/bilder/geschichte-absolutismus/nachweis.yaml`): Rigaud-Porträt Ludwigs XIV. (1701) als `labelled-figure`, Plan von Versailles (Delagrive 1746) als `labelled-figure`, Karlsruhe (Bodenehr 1721) als `figure`, alle in `src/images/` mit `licence: LicenseRef-PD`. Nachzeichnungen sind nicht erlaubt. Eigene SVG nur für das Schaubild und den Kreislauf des Merkantilismus (`merkantilismus-kreislauf.svg`), Beschriftung übersetzbar (kein Text im SVG).
- Herkunft der kopierten Komponenten steht im Dateikopf.

## Sources

Lernlandkarte; Fachliteratur zu Ludwig XIV., Colbert, Versailles; Quellenauszüge als eigene Übersetzung oder Nacherzählung, gekennzeichnet. Unbelegtes bleibt weg.

## Adding a chapter or round

1. Kompetenz aus der Karte wählen. 2. `src/<kapitel>/chapter.yaml` anlegen, Seiten in `pages`, Kapitel in `src/app.yaml` unter `chapters`. 3. Seite nach dem Muster einer vorhandenen schreiben (Ziel, Material, Übung), beide Sprachen. 4. Neue Strahlen im Schaubild ergänzen. 5. `npx vp check --fix`, `npx --no -- lernapps check`, commit.

## Language and open tasks

- German after Wolf Schneider, English alike: one idea per paragraph, links spelled out (weil, deshalb, trotzdem),
  the motives of king, nobles, townspeople and peasants. A sentence before each table or diagram says which question
  it answers. "Darstellung" only next to a source.
- Each chapter ends with an `open-task` on the situation and motives of the groups, with a model answer. `scope` in
  `app.yaml` and on every page.
- Choice options are not shuffled: put the correct one at changing positions.

## Rules learned from mistakes

- Jede Rückmeldung sagt, warum, und verrät die Lösung nicht. Keine Zahl in den Optionen von `ordering`.
- Eine Kompetenz, die die App übt, bekommt keine Wiederholungsseite: Kapitel 2 beginnt mit dem Zeitstrahl auf der Seite `merkantilismus`.
