# French from Scratch — tracker

A single self-contained page for learning French from A1.2: the study protocol, a prompt library
for AI voice tutoring, a dictation method, an Anki deck design, and progress tracking with charts.

**→ [Open the tracker](https://timdewet.github.io/french-tracker/)**

No build step, no dependencies, no network. One HTML file with inline CSS and JS — double-click it
or serve it anywhere. Progress lives in the browser's `localStorage`, with JSON export/import to
move it between devices.

## What's in it

- **Protocole** — the five rules, the daily and weekly loops, and an honest note on why passive
  listening is low-yield before A2.
- **Tuteur** — standing instructions that stop a voice model from being charitable about your
  pronunciation, 18 scenarios, a dictation loop, and an error-extraction prompt that emits rows
  in the deck's own format. All copy-to-clipboard.
- **Deck** — the design of a four-note-type Anki deck (vocabulary, dictée, verb conjugation,
  minimal pairs) and the GUID contract that lets it be rebuilt without losing review history.
- **Journal** — a ten-category error taxonomy and what the mix means over time.
- **Tableau de bord** — dictation accuracy and minimal-pair discrimination against their targets,
  plus an error-mix chart coloured so that improvement shows up as a change in colour, not just
  a change in height.

## Why it exists

The bottleneck at A1.2 is not knowledge, it is hours of producing and parsing speech under time
pressure. AI voice tutors supply those hours, but they understand your worst French flawlessly —
speech recognition is built to be robust to accents — so they remove the one signal that teaches
you most. Nearly everything here is a response to that problem: make the tutor act on what you
actually said, and let something character-exact do the scoring.

The Anki deck builder that accompanies this page is kept in a separate private repository.

## Licence

The page is my own writing, shared in case it is useful. No affiliation with Anki, Édito, Défi or
any language school.
