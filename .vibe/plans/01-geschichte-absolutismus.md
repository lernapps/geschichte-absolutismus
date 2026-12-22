---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 3
failedChecks: { app-content-guide: 3, checks-pass: 1, usable-at-360px: 1 }
---

# Plan: geschichte-absolutismus, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-18. Explore, Plan, Code, Commit.*

## Goal

Lernende klären an Ludwig XIV. und seinem Sonnenschaubild, was Absolutismus ist, wie Macht inszeniert wird und wie daraus mit Beamten, Heer und Merkantilismus der moderne Staat entsteht. Zwei Kapitel, Deutsch und Englisch.

## Key decisions

- Archetyp `explainer`: Seiten mit Erklärung, Quellen, Schaubild und Übungen; keine Zeitdruck-/Spielform nötig.
- Vorgaben des Epics (Branch `vorgaben`, `regeln.md`) gelten vor dem Issue. Auftraggeber ist der Orchestrator, nicht ein Mensch im Chat; Checkpoints werden gemeldet, nicht abgewartet.
- Komponenten: G-01 `ZeitstrahlAnzeige` und G-03 `SchaubildAnzeige` kopiert; G-03 um Form `sonne` erweitert (Kern bleibt).
- Herrscherporträt (Rigaud) als `labelled-figure`; wenn Wikimedia gesperrt ist, eigene SVG-Nachzeichnung, als solche benannt.
- Stufe 7-8 nur intern, nie in Texten.

## Notes

- Strang `geschichte/fruehe-neuzeit`. Kompetenzen: Kapitel 1: `absolutismus` (Schritt 1), `versailles-und-hof` (Schritt 2), `absolutismus-in-deutschland` (Schritt 3). Kapitel 2: `merkantilismus`, `moderner-staat` (beide Schritt 2, bauen auf `absolutismus`).
- Voraussetzung außerhalb: `herrschaftsformen` (5-6): Sammel-Wiederholung (`recap`) am Anfang von Kapitel 1.
- Üben (Geschichte-Muster): Quelle und Kontext (`quote` + `single-choice`), Chronologie (`ordering` ohne Zahlen), Urteilen (`true-false` mit Begründung), Zuordnen (`matching`), erklären (`single-choice` mit plausiblen falschen Erklärungen).
- Leitquellen: Rigaud-Porträt Ludwigs XIV. (1701), Plan von Versailles; Zitat „L'État, c'est moi“ ist nicht belegt (Tradition) und wird nur so genannt.
- **Seiten.** Kapitel `sonnenkoenig` (Der Sonnenkönig und sein Hof): `wiederholung` (recap, Herrschaftsformen + Zeitstrahl) · `absolutismus` · `versailles` · `fuersten-in-deutschland` (Gegenwartsbezug, Urteil). Kapitel `staat-und-wirtschaft`: `wiederholung` (recap: Absolutismus, Sonne) · `merkantilismus` · `moderner-staat` (Urteil, Gegenwartsbezug). Nicht geübte Voraussetzung: `herrschaftsformen` (Recap in Kapitel 1).
- **Ableiten statt nur lesen.** absolutismus: Lernende ordnen Aussagen aus Quellen („Macht nur beim König“) der Herrschaftsform zu und füllen das Sonnenschaubild; Irrtum: Absolutismus = Willkür ohne Pflichten / Zitat „L'État, c'est moi“ ist echt. versailles: Porträt Stück für Stück deuten (Krone, Schwert, Mantel, Pose), Irrtum: Hof = nur Luxus, Zweck war Kontrolle des Adels. fuersten-in-deutschland: Merkmale am Schloss erkennen; Irrtum: alle deutschen Fürsten waren gleich mächtig. merkantilismus: Kreislauf (Rohstoffe → Manufaktur → Export → Zölle → Kasse) selbst ordnen; Irrtum: Reichtum = Menge Gold/ freier Handel. moderner-staat: Wirkung von Beamten, Steuern und Heer auf die Kasse nachvollziehen; Irrtum: „Heer kostet nur“.
- **Scope.** Drin: Ludwig XIV. und Frankreich, Colbert, Preußen/Beispielschlösser deutscher Fürsten. Draußen: Aufklärung/Gewaltenteilung (#515), Dreißigjähriger Krieg im Detail, aufgeklärter Absolutismus ausführlich. Daten: Quellenauszüge als eigene Übersetzung/Nacherzählung. Sprachen: de, en vollständig.
- **Prüfer (Lernende, Fach), eingearbeitet:** Zitat-Herkunft (Sekretäre, Entwürfe), Sonnenkönig später, Rigaud-Bestellung und Louvre, Wilhelmshöhe als Park, Steuerprivilegien (Taille), „kaum gebunden“, Adel = Hochadel, Plan-Deutung vorsichtig, Quiz-Fragen neutraler. Offen/ungeprüft (ohne Websuche): Fundstelle der Mémoires, Ämterkauf-Details, Zahlen zum Heer Frankreichs.
- **Unbelegt / zu prüfen:** Zitate und Schlossbeispiele im Fachcheck; Bilder: Rigaud (1701, gemeinfrei) falls Wikimedia gesperrt: eigene SVG-Nachzeichnung.
- Offen/ungeprüft: Quellenlage der Zitate wird im Fachcheck geprüft.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator (Auftrag): "Arbeite autonom bis zum Vorschau-PR. Checkpoints per send_message melden, nicht warten." Recherche gemeldet.

### Answers

- Goal: Zwei Kapitel nach Issue #514: Sonnenkönig und Hof; Staat und Wirtschaft. Schaubild der Sonne wächst. (Auftrag des Orchestrators)
- Learners: Geschichte, Stufe 7-8 (nur intern), Vorwissen: Herrschaftsformen der Antike.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: Deutsch und Englisch (vollständig).
- Look and feel: fixed by the archetype.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator (Auftrag): "Arbeite autonom bis zum Vorschau-PR. Checkpoints per send_message melden, nicht warten."

### Content method

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->
- **Muster:** Quelle und Kontext (`quote` mit Herkunft + Quellenkärtchen als `table`; `single-choice` zur Deutung); Zuordnen (`matching`); Abläufe (`ordering` ohne Zahlen in den Optionen); Urteilen (`true-false` mit Begründung, `multiple-choice` für Belege).
- **Seitenstruktur:** Leitfrage am Kapitelanfang, Urteil am Ende der letzten Seite; Gegenwartsbezug am Ende (Schloss der Region; Steuern und Beamte heute).
- **Komponenten:** `ZeitstrahlAnzeige` (G-01) auf der Wiederholungsseite jedes Kapitels, `SchaubildAnzeige` (G-03, neu Form `sonne`) auf den Seiten, wächst: Ludwig + Hof; + Kirche; Kap. 2 + Wirtschaft, Verwaltung, Heer. Beide zeigen nur. Kein Block kann Strahlenschaubild oder Zeitstrahl.
- **Figuren:** Rigaud-Porträt als `labelled-figure` (SVG-Nachzeichnung, falls Wikimedia gesperrt); Versailles-Plan als eigene SVG; Kreislauf Merkantilismus als eigene SVG.
- **Daten:** Quellen als eigene Übersetzung oder Nacherzählung, gekennzeichnet. Glossarbegriffe je einmal.
- **Pro Seite (Einstieg · Wechsel · Belohnung · Geschichte):** absolutismus: Frage „Wer entscheidet im Land?“ · Quelle, Zuordnen, Sonne anlegen · Sonne mit dem König · Leitfrage. versailles: Porträt entschlüsseln · Plan, Tagesablauf ordnen · Sonne + Hof · Macht zeigen. fuersten-in-deutschland: Schloss erkennen · Merkmale zuordnen · Sonne + Nachahmer · Urteil. merkantilismus: Kasse des Königs · Kreislauf ordnen · Sonne + Wirtschaft · Colbert. moderner-staat: Wer bezahlt das Heer? · Beamte, Steuern, Heer zuordnen · volle Sonne · Urteil, Gegenwart.
- **Später ergänzen:** neue Seite in `chapter.yaml`; Strahlen des Schaubilds stehen in `src/data/`.


## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [ ] Load skill `lernapps-explainer`.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [ ] Kopiere G-01 und G-03 aus vorgaben (Herkunft im Dateikopf), baue Form sonne in G-03 mit Test, melde Pfad und Commit; Seite wiederholung (Kap. 1, Zeitstrahl) und Seite absolutismus mit Sonne, Quelle, Übungen
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Kapitel 1 Seite versailles: Rigaud-Porträt als labelled-figure, Plan, Übungen, Sonne mit Hof
- [ ] Kapitel 1 Seite fuersten-in-deutschland: Schlossbeispiele, Urteil, Gegenwartsbezug
- [ ] Kapitel 2: wiederholung (Zeitstrahl) und Seite merkantilismus mit Kreislauf-SVG, Sonne + Wirtschaft
- [ ] Kapitel 2 Seite moderner-staat: Beamte, Steuern, Heer, Urteil, Gegenwartsbezug
- [ ] Englische Fassung aller Seiten, Glossar, Medienübersicht, Bildnachweise
- [ ] Zwei Prüfer (Lernende, Fach) beauftragen, Funde einarbeiten
<!-- tasks: pages (6 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
