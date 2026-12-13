# English Corner

A small website for university English classes, with games, speaking activities and printable handouts for levels A2 to C2. It has three pages.

## Pages

- **English Corner** (`index.html`): pick your level at the top and the games, quests and scrolls follow it.
- **Daily Parchment** (`daily-parchment.html`): a C1 to C2 seminar page with etymology, register and debate tasks.
- **Fairytale Corner** (`fairytale-corner.html`): a story prompt forge, a tale swap exercise, a folklore glossary, riddles and a storyteller's toolkit.
- **Speaking Corner** (`speaking-corner.html`): a speaking-test practice map. Seven stops (warm-up, three Part 1 topics, a cue card tower with preparation and speaking timers, Part 3 discussion and a final self-check), a hidden-ink sample answer and three secret passages with phrases and tips. Content is in the `STOPS`, `CARDS`, `P3`, `CHECK`, `SECRETS` and `INK` arrays.

## What is on the home page

| Part | What it does |
|---|---|
| **Spell scramble** | A different task at each level. A2: unscramble campus words. B1: build a sentence from pieces. B2: unscramble a word to fill an academic sentence. C1: build formal sentences with inversion and participle clauses. C2: unscramble rare words from their definitions. |
| **Potion match** | A memory game with pictures. Pairs per game depend on the level (6 at A2 up to 14 at C2). The pictures change places and change selection every new game. Each pair found shows its English name and meaning. |
| **Crystal ball** | A speaking question for the level, with a timer (45 seconds at A2, up to 120 at C1 and C2). |
| **Quests** | 30 classroom activities from A1 to C2, filtered by level. |
| **Scrolls** | One handout per level with three tasks and a writing prompt. Show answers, print or save as PDF, or copy as text. |

## How to run

Open `index.html` in a web browser. Nothing needs installing. Fonts load from Google Fonts; without internet the page uses a system font.

## How to edit the content

Open `index.html` in a text editor and find `EDIT YOUR CONTENT HERE`.

| List | What it holds |
|---|---|
| `SPELL` | Spell scramble tasks for each level. Word tasks are `[answer, hint]` or `[answer, hint, "sentence with ____"]`. Sentence tasks are pieces separated by `/` in the correct order. |
| `SPEAK` | Speaking questions and timer seconds for each level |
| `PIC` and `PAIRS_BY_LEVEL` | Pictures, names and meanings for Potion match, and pairs per level |
| `SCROLLS` | The handout for each level: tasks as `[name, instruction, [[question, answer]]]` and a writing prompt |
| `ACTS` | Quests: `["Name","Level","Time","Instructions"]` |

Pictures are in `assets/`. Separate list items with commas, save, then refresh the browser.

## How to print a handout

Choose your level, press **Print or save as PDF** and print or choose "Save as PDF". Press **Show answers** first if you want the answer key on paper.

## How to publish for free

On GitHub, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save. The site appears at `https://USERNAME.github.io/REPOSITORY/` after a few minutes.

## Security and accessibility

- Pages are static and make no network requests of their own. Typed text is shown with `textContent` (or escaped) and nothing is sent anywhere.
- Home, Fairytale Corner and Speaking Corner set a Content Security Policy in a meta tag, a no-referrer policy and no object or form targets. Daily Parchment now uses a built, self-hosted stylesheet (`assets/tailwind.css`) instead of the Tailwind CDN, so it has the same strict policy. If you add new Tailwind classes to `daily-parchment.html`, rebuild it with `npx tailwindcss@3.4.17 -c tailwind.config.js -i in.css -o assets/tailwind.css --minify`, where `in.css` holds the three `@tailwind` lines and the config sets `content` to the page and `darkMode: ['variant','&:is([data-mode="nox"] *)']`.
- Pages have a skip link, a `main` landmark, labelled controls, visible focus rings, keyboard-operable map stops and respect the reduced-motion setting. Checked with axe-core (WCAG 2.1 AA) with no violations on all four pages, including every house colour in light and dark mode on Daily Parchment.
