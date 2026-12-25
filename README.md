# IELTS Learning Universe

An offline-first, gamified English learning ecosystem that takes a B1 learner through B2 and C1 up to IELTS Academic Band 7.0–8.0+ practice level. It is a complete, runnable React + TypeScript web application: 19 interconnected study modules, 2,679 curated vocabulary entries, 5 mock papers, spaced-repetition revision, a rule-based writing/speaking analyser, an adaptive study engine, a personal library and a progress-report exporter.

Everything runs locally in the browser with data persisted to `localStorage` (key `ilu-state-v1`). No account, cloud service or API key is required.

---

## Quick start

Requirements: **Node.js 18+** (developed on Node 24) and npm.

```bash
npm install        # install dependencies
npm run dev        # start the dev server → http://localhost:5173
```

Open http://localhost:5173, complete the short onboarding (name, level, target band, exam date, daily study budget), then either take the placement diagnostic or skip it to land on the dashboard.

### Other scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite dev server with hot reload (proxies `/api` → `http://localhost:8787` for the optional AI proxy) |
| `npm run build` | Type-checks (`tsc --noEmit`, tests included) and builds the production bundle into `dist/` |
| `npm run preview` | Serves the production build locally (e.g. `http://localhost:4173`) |
| `npm test` | Runs the Vitest suite (8 files, 56 tests) |
| `npm run validate:content` | Content-integrity validator over every data module (see below) |
| `npm run ai-proxy` | Starts the optional local AI proxy server on `127.0.0.1:8787` |

> The production bundle is a single JS chunk (~1.7 MB, ~546 kB gzipped) because of the large curated content. Vite prints a chunk-size warning; it is informational only.

---

## The 19 modules

| # | Module | Route | Highlights |
| --- | --- | --- | --- |
| 1 | Learning Dashboard | `#/dashboard` | XP, level, streak, daily goal ring, skill snapshot, due reviews, recommendations |
| 2 | My Learning Journey | `#/journey` | 5-stage, 20-week, 116-lesson roadmap whose every lesson reference resolves to real content |
| 3 | Daily Study | `#/daily` | Time-boxed plan built from your profile, weakest skills and due reviews |
| 4 | Listening Academy | `#/listening` | 10 lessons, 76 questions; script playback via browser text-to-speech (labelled as practice, not real exam audio) |
| 5 | Reading Academy | `#/reading` | 10 passages, 70 questions covering IELTS question types |
| 6 | Writing Studio | `#/writing` | 12 tasks (6 Task 1 charts: line/bar/pie/table/process/map; 6 Task 2 essays), model answers, checklists, rule-based analyser |
| 7 | Speaking Studio | `#/speaking` | 15 tasks across Parts 1–3, cue cards with timers, sample answers, optional speech-recognition recording |
| 8 | Grammar Mastery Lab | `#/grammar` | 18 lessons with Arabic explanations, examples, 108+ quiz questions, per-lesson challenge sets, revision cards |
| 9 | Vocabulary Universe | `#/vocabulary` | 2,679 entries across 20 topics, 8 collections; flashcards, quizzes, spelling, matching, fill-blank, favourites, difficult/mastered lists, SRS |
| 10 | Pronunciation & Fluency Lab | `#/pronunciation` | 7 lessons, 6 drills, IPA, shadowing via TTS |
| 11 | Academic English & Research Hub | `#/academic` | 6 collections, 7 guides, phrase bank |
| 12 | Revision Center | `#/revision` | SM-2-style spaced repetition (Again / Hard / Good / Easy), personalised due queue, retention stats |
| 13 | Learning Games | `#/games` | 20 playable modes across 6 engines: quiz, order, match, transform, speak, debate |
| 14 | IELTS Mock Exam Center | `#/mock` | 5 papers including a full four-section mock; band conversion tables; clear "not official" disclaimer |
| 15 | Performance Analytics | `#/analytics` | Skill radar, charts, history, CSV and PDF report export (built-in text-PDF generator, no dependency) |
| 16 | Study Planner | `#/planner` | Full task CRUD, calendar, exam countdown, auto-generated schedules added to or replacing the plan |
| 17 | AI Learning Assistant | `#/assistant` | Level-adaptive (B1/B2/C1) chat with English/Arabic support; optional secure proxy to a real LLM; honest built-in rule-based fallback |
| 18 | Personal Library | `#/library` | Saved items, favourites, notes, mistake log, word lookup with IPA and Arabic |
| 19 | Settings | `#/settings` | Profile, daily budget, language, AI endpoint, export/import/backup/restore, reset |

Onboarding (`#/onboarding`) and the adaptive placement diagnostic (`#/diagnostic`) sit in front of the dashboard.

---

## Content integrity and validator

All learning content is **original** and written for this app; no copyrighted IELTS material is reproduced.

`npm run validate:content` loads the real TypeScript data modules through Vite and verifies:

- grammar, reading, listening, writing, speaking, games, mocks, roadmap, pronunciation, academic and diagnostic counts and references;
- every mock-paper and roadmap reference resolves to an existing item;
- vocabulary metadata is clean: unique ids and words, valid levels/topics/difficulty ranges, non-empty definitions/examples/Arabic, and IPA present (or an explicitly labelled derived word-family form);
- **every quiz question self-grades its own declared answer as correct** (`isCorrect(q, q.answer)`);
- band conversion tables are monotonic and cover 0–100%;
- the SRS scheduler behaves as documented.

Current result: **0 errors, 0 warnings** (2,679 vocab entries; 18 grammar lessons; 10 reading; 10 listening; 12 writing; 15 speaking; 20 games; 5 mocks; 5 roadmap stages / 20 weeks / 116 lessons; 7 pronunciation lessons / 6 drills; 6 academic collections / 7 guides; diagnostic populated).

---

## Testing

```bash
npm test                  # 8 files, 56 tests, Node environment
npm run validate:content  # content-integrity checks (see above)
npm run build             # includes strict TypeScript check over src/ and tests/
```

| Test file | Covers |
| --- | --- |
| `tests/srs.test.ts` | SM-2 scheduler: first intervals, Good/Hard/Easy/Again, ease bounds, previews, due ordering, mastery |
| `tests/quiz.test.ts` | Grading for mcq/tfng/ynng/multi/fill/order, normalization, accepted variants, numeric equivalence, scoring |
| `tests/writing.test.ts` | Sentence splitting, tokenization, essay metrics, band estimation, informal-language flags, prompt coverage |
| `tests/speech.test.ts` | Transcript metrics (WPM, keywords, band, filler penalties), empty/short input, capability probes |
| `tests/storage.test.ts` | Default state, export marker, round-trip, validation/rejection of malformed imports, merge with defaults, history caps |
| `tests/adaptive.test.ts` | Weighted skill score, CEFR thresholds, band mapping, diagnostic result, recommendations, daily plan, pacing |
| `tests/report.test.ts` | PDF structure (header, catalog/pages, xref, trailer, EOF), ASCII-only escaping, pagination, footer, empty input |
| `tests/content.test.ts` | Vocabulary requirements, self-grading of 250+ questions, curriculum coverage, mock/roadmap reference resolution, band tables |

### Browser / manual check notes

The app was smoke-tested in a Chromium-based in-app browser: onboarding, all 20 top-level routes plus detail routes, AI assistant (English/Arabic/vocab/grammar/plan intents), mock listening flow, planner auto-generation and task completion (XP + achievements), grammar quiz grading with mistake hand-off to the Revision Center, and the Revision Center counters. There were no console errors.

Some capabilities depend on browser APIs and cannot be verified headlessly: speech synthesis (TTS audio output) and speech recognition (microphone). Where a browser does not support them, the UI detects this and explains it rather than pretending they work.

---

## Optional AI assistant (secure proxy)

The AI Assistant works **out of the box** with a built-in, rule-based local responder (clearly labelled as a built-in study assistant, not an AI model). To connect a real LLM:

1. Start the proxy with your provider key set **only in the server environment** (never in `.env` files shipped to the browser, never in frontend code):

   ```bash
   # Git Bash / macOS / Linux
   OPENAI_API_KEY=sk-... npm run ai-proxy

   # Windows PowerShell
   $env:OPENAI_API_KEY="sk-..."; npm run ai-proxy
   ```

   Optional environment variables:

   | Variable | Default | Purpose |
   | --- | --- | --- |
   | `OPENAI_API_KEY` | – | Required for live replies. Held server-side only. |
   | `OPENAI_MODEL` | `gpt-4o-mini` | Chat model id |
   | `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Any OpenAI-compatible endpoint |
   | `PORT` | `8787` | Proxy port |
   | `HOST` | `127.0.0.1` | Bind address |
   | `ALLOWED_ORIGIN` | – | Optional extra CORS origin (localhost origins are always allowed) |

2. Keep `npm run dev` running in another terminal. Vite proxies `/api` to `http://localhost:8787`, so the browser only ever talks to its own origin.
3. In **Settings → AI Learning Assistant → AI proxy endpoint base URL**, keep the default `/api` (or point to another proxy base) and use "Check connection". The assistant shows whether the proxy is configured via `GET /api/status`.

Proxy behaviour:

- `GET /api/status` → `{ ok, configured, model?, message }`
- `POST /api/chat` with `{ messages, level, lang, goal }` (body limit 64 KB, message limit 4,000 chars, last 12 history turns) → `{ reply, model }`
- The system prompt is CEFR-aware for B1/B2/C1, supports Arabic explanations, and instructs the model to present band/CEFR figures as practice estimates.
- Errors are mapped (400/405/413/502/503/504) without leaking the key; logs contain only method, path, status and duration.
- If the key is missing or the proxy is unreachable, the client **honestly falls back** to the built-in responder and tells the user why.

Without a proxy the static production build still works fully; only the live-LLM replies are unavailable.

---

## Your data: storage, backup, restore, reset

- All progress lives in `localStorage` under `ilu-state-v1` (profile, XP, streak, per-module progress, SRS items, mistakes, planner tasks, library, chat history).
- **Settings → Your data**: export a JSON backup (`Export full backup (JSON)`), import a backup (`Import backup (JSON)` — validated and confirmed before replacing anything), with defaults merged for any missing fields; **Settings → Danger zone** offers `Reset all app data` behind a confirmation modal.
- Imports are validated: malformed JSON, unrelated files and clearly incomplete objects are rejected with an explanatory message.
- History arrays are capped (activity 400 entries, assistant 60) so the state cannot grow without bound.

---

## Honesty & integrity notes

- **Practice estimates only.** Every CEFR level, IELTS band, sub-score and overall band shown anywhere is a practice estimate produced by local rule-based formulas. None of it is an official IELTS result or an examiner's judgement.
- **Not examiner-level scoring.** The Writing and Speaking analysers are transparent rule-based heuristics (length, structure, linking words, lexical diversity, repetition, informal markers, WPM, fillers, keyword coverage). They are labelled "rule-based" and never claim to reproduce official marking accuracy.
- **Listening is practice, not an authentic exam.** Listening lessons and mock listening sections use scripts played through the browser's text-to-speech engine, and the UI states this; they are not recordings of real exam audio.
- **Rule-based is called rule-based.** The local assistant, adaptive engine and analysers are described as rule-based. They are not labelled "AI" unless a real LLM is configured through the proxy, and even then the fallback message says which responder answered.
- **No invented phonetics.** Curated IPA is shown where provided. Auto-expanded word-family forms without their own IPA display "form of …" instead of a guessed transcription.
- **Original content.** All passages, questions, scripts, model answers and vocabulary entries were written for this project; nothing is reproduced from official IELTS materials.
- **No key in the browser.** The API key exists only in the proxy's server environment.

---

## Project structure

```
├─ index.html
├─ package.json / tsconfig.json / vite.config.ts
├─ server/
│  └─ ai-proxy.mjs            # Optional zero-dependency AI proxy (Node http + fetch)
├─ scripts/
│  └─ validate-content.mjs    # Content integrity validator
├─ src/
│  ├─ main.tsx / App.tsx      # HashRouter, sidebar layout, route guard
│  ├─ styles.css              # Custom design system (no UI framework)
│  ├─ types.ts                # All data model types
│  ├─ store/                  # AppProvider, useApp, toasts, persistence
│  ├─ components/             # Shared UI (charts, quiz runner, modals, icons…)
│  ├─ lib/
│  │  ├─ adaptive.ts          # Skill profile, CEFR/band estimates, recommendations, plans
│  │  ├─ ai.ts                # Assistant: rule-based responder + proxy client
│  │  ├─ gamification.ts      # XP, levels, streaks, achievements
│  │  ├─ progress.ts          # Progress helpers
│  │  ├─ quiz.ts              # Answer grading for every question type
│  │  ├─ report.ts            # Text-PDF report generator
│  │  ├─ speech.ts            # Speaking metrics + TTS/SR capability probes
│  │  ├─ srs.ts               # SM-2-style scheduler
│  │  ├─ storage.ts           # State schema, export/import/validation
│  │  ├─ utils.ts             # Dates, formatting, ids
│  │  └─ writing.ts           # Rule-based writing analyser
│  ├─ data/
│  │  ├─ grammar/             # 18 lessons (Arabic explanations included)
│  │  ├─ reading/ listening/  # 10 passages / 10 lessons
│  │  ├─ writing.ts speaking.ts pronunciation.ts academic.ts
│  │  ├─ games.ts mocks.ts roadmap.ts diagnostic.ts helpers.ts
│  │  └─ vocab/               # Builder + 20 topic files + 8 collections + stats
│  └─ pages/                  # 29 page components (one per route)
└─ tests/                     # 8 Vitest files, 56 tests
```

---

## Customisation tips

- **Content** lives entirely in `src/data/`. Vocabulary files use a pipe-delimited line format (`word|ipa|pos|level|definition|arabic|example|ielts|difficulty`) handled by `src/data/vocab/builder.ts`; after editing any data file run `npm run validate:content` and `npm test` to catch broken references or ungradable questions.
- **Routes** are declared in `src/App.tsx`; the sidebar navigation is defined alongside it.
- **Styling** is in `src/styles.css` using CSS custom properties for the palette and spacing.

## Troubleshooting

- **Port 5173 already in use** — stop the other process or run `npm run dev -- --port 5174`.
- **AI assistant says "not configured"** — the proxy is running without `OPENAI_API_KEY`, or `npm run ai-proxy` is not running. The local responder still works.
- **No audio / microphone** — the browser lacks Web Speech support or permission was denied; the UI reports this instead of failing silently.
- **Blank page after moving `dist/`** — the app uses hash routing, so it can be served from any static path as long as `index.html` and `assets/` stay together.
- **Starting over** — use Settings → Reset data, or clear the `ilu-state-v1` key in browser dev tools.
