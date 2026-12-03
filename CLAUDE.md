# Nederlands · Test 1.2

A Dutch (Flemish, NT2 level A2) study app for one learner, built for her written exam with the book *Zo gezegd 1.2*.
Live at **https://ian-cailliau.github.io/nederlands/** (GitHub Pages from `main`, folder `/`). It is the sibling of the Polish app (`Ian-Cailliau/Polish`): same layout, rounds, levels, scoring, result sheet, cheat sheet, sync and feedback button.

- **Exams (both books, set in `content/exam.json`):** CVO Miras exam **early January 2027** (speaking, listening, reading and writing) and the government exam on **21 January 2027** (reading and writing). Goal: everything learned by **5 January** (`date`, the daily goal counts down to it). Perfectum is in scope. The first exam (29 October 2026, H1/3/4/5, SD1/3/4/5) is kept under `previous`.
- **When in doubt, Flemish over Netherlands Dutch** (de gsm, de zetel, het toestel, Proficiat, Allez). Screens use Dutch labels; explanations are in English.

## Two books
*Zo gezegd 1.2* has two books: **schrijven & lezen** (writing and reading: chapters H1–H8, files `ch1.json … ch8.json`) and **spreken & luisteren** (speaking and listening: its own chapters 1–7, shown in the app as **SL1–SL7**, stored as `ch11.json … ch17.json` with `"ch": 11…17`, `"label": "SL1"…`). Chapter numbers overlap between the books, so tell them apart by the title on the blue opener page. A word already in either book is not added again.

## When photos of book pages arrive
Follow **`docs/ADD-CONTENT.md`** step by step. Content is plain JSON in `content/`; adding words, sentences, rules, reading texts or exam changes never needs code. If something would need code (a new kind of exercise), say so and ask before building it.

## Layout
- `content/ch*.json` – per chapter: `words`, `sentences` (*Dit kan ik!*), `reading` (texts + multiple-choice questions), `listening` (conversations the phone reads + questions, SL chapters), `speaking` (situations + accepted answers, SL chapters) · `content/rules.json` – grammar rules + extra lexicon the checker knows · `content/exam.json` – exam dates, scope, writing tasks (`drills`: SD1/3/4/5 with pictures; SD2, SD6, SD7, SD8, SL1, SL6 with a prompt, a `spec` and a `model`), model texts, people / rooms / places the drills draw.
- `src/app.html` – the whole app (vanilla JS, one file). Content is inlined at build time (`const CONTENT=/*CONTENT*/null;`).
- `src/build.py` – builds the Pages version into the repo root (`index.html`, `manifest.webmanifest`, `sw.js`, icons) and adds gist sync + the feedback button. `src/icon.svg` / `src/icon.png` – the app icon (de / het).
- `src/check_content.py` – schema check of `content/`.
- `src/tests/` – Playwright tests; `sh src/tests/run.sh` runs them all (`fast` skips the slow round play-through).

## Rules that must never break
- **Ids are progress keys.** Never change, reuse or delete an existing `id` (words, sentences, rule ids in `exam.json` places). New ids follow the patterns in `docs/ADD-CONTENT.md`. `src/tests/terms.js` guards this.
- Progress lives in localStorage `nl-test12`, the open round in `nl-test12-round`, sync token / gist in `nl-gh-token` / `nl-gh-gist` (private gist "nederlands-test-1.2 progress", file `nederlands-progress.json`). Never mix with the Polish keys (`pl-…`).
- Do not commit photos of the book or personal details (the repo is public). Put only extracted words and short example sentences in `content/`.
- Look: the "Tegels" palette (ink blue `#233A5E`, ochre `#D9A441`, terracotta pen `#B0502D`, cream paper `#F4EFE5`), Bricolage Grotesque / Source Sans 3 / Caveat. No lions, no black-and-yellow.

## Build, test, deploy
```
python3 src/check_content.py           # content schema
sh src/tests/run.sh                    # build into a temp folder, serve, run all tests
python3 src/build.py                   # build into the repo root
git add -A && git commit && git push   # Pages redeploys from main in about a minute
```
Tests need Node + `playwright-core` (here: `/opt/npm-tools/node_modules`, added to `NODE_PATH` by `run.sh`) and Python with Pillow. After adding content: `sh src/tests/run.sh update` records the new ids in the terms fixture (it refuses if an existing term changed) and runs the fast tests.

Commit messages list what changed; push to `main`. If a push is refused, stop and say so.
