# Study Hub — CIV 517, ECP 133 & Law 182

Interactive exam site with a course-selection homepage. Pick a course, then open its exams and question bank.

## Live site

- **Firebase Hosting:** https://construction-study-hub.web.app
- **GitHub Pages:** https://alkhadrawy-uaq.github.io/construction-study-hub/

Old addresses (https://civ517-quiz.web.app and the old GitHub Pages path) redirect to the new ones.

## Courses

| Course | What is inside | Entry point |
| --- | --- | --- |
| **CIV 517 — Construction Economics** | Park 6 (annual equivalent worth) & Park 7 (rate-of-return analysis): 84 question types with fresh numbers on every attempt, 50-question / 40-minute timed exams, study mode, coverage tracker, Arabic explanations, interest-factor calculator | `docs/apps/civ517/` |
| **ECP 133 — Egyptian Code of Construction Project Management** | 26 exams, 467 questions across the 8 project stages and Appendix 2; practice and timed modes; every answer cites its page, line and paragraph and highlights it on the source page | `docs/apps/code-law/#code` |
| **Law 182/2018 — Contracts, Executive Regulations & Price Adjustment** | 14 exams, 220 questions on Law 182, its Executive Regulations and the price-adjustment equation; past-paper written answers with key words | `docs/apps/code-law/#law` |

### Extra tools (Egyptian Code & Law 182 app)

- **RACI trainer** (`#raci`) — 280 activities across the 8 stages; study mode or test-yourself mode.
- **Equation drill** (`#drill`) — price-adjustment compensation problems with new figures and a worked solution.
- **Sources & coverage** (`#sources`) — documents, pages cited and notes.

## Project layout

```
docs/index.html                    course-selection homepage (Study Hub)
docs/apps/civ517/index.html        CIV 517 quiz generator (single self-contained file)
docs/apps/code-law/index.html      Egyptian Code & Law 182 exams app
docs/apps/code-law/*.json          question bank, exams, RACI matrices, written answers, page map
docs/apps/code-law/pages/*.webp    56 source-page scans used for the highlighted citations
firebase.json                      Firebase Hosting config (public dir: docs)
.firebaserc                        default Firebase project: construction-study-hub
```

## Progress storage

All progress is saved in the browser's `localStorage` only:

- CIV 517: key `civ517-gen-v1`
- Egyptian Code & Law 182: key `epm-exams-1`

The homepage reads these keys to show per-course progress bars.

## Run locally

Serve the `docs/` folder over HTTP (the Code & Law app fetches its JSON files):

```bash
python -m http.server 8765 --directory docs
```

Then open http://localhost:8765/.

## Deploy

```bash
npx firebase-tools deploy --only hosting --project construction-study-hub
```

GitHub Pages serves the same `docs/` folder from the `main` branch.
