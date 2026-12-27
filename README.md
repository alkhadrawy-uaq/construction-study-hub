# CIV 517 — Quiz Generator (Park Ch. 6 & 7)

Interactive exam generator for **CIV 517 Construction Economics**, covering:

- **Park 6** — Annual equivalent worth
- **Park 7** — Rate-of-return analysis

84 question types with fresh numbers on every attempt.

## Live site

- **Firebase Hosting:** https://civ517-quiz.web.app
- **GitHub Pages:** https://alkhadrawy-uaq.github.io/civ517-quiz/

## Features

- **Exam mode** — 50 questions (25 per chapter), 40-minute timer, auto-submit, score breakdown and full explanations (English question, Arabic explanation).
- **Study mode** — practise by chapter and question type, filter by "not tried yet" / "wrong answers", and generate new numbers for any question.
- **Coverage** — see which question types you have answered correctly across all attempts.
- **Interest factors** — built-in compound interest factor calculator (F/P, P/F, F/A, A/F, P/A, A/P, P/G, A/G).
- Everything is stored locally in the browser (`localStorage`); no server, no tracking, no external resources.

## Project layout

```
docs/index.html   single self-contained page (the whole site)
firebase.json     Firebase Hosting config (public dir: docs)
.firebaserc       default Firebase project: civ517-quiz
```

## Run locally

Open `docs/index.html` in any modern browser.

## Deploy

```bash
npm i -g firebase-tools
firebase login
firebase deploy --only hosting --project civ517-quiz
```

GitHub Pages serves the same `docs/` folder from the `main` branch.
