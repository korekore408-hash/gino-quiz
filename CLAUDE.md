# CLAUDE.md — 技能士検定 Quiz App

## Project Overview

A Japanese vocational skills examination (技能士検定) quiz web app built with **Next.js 14**. Users select a manufacturing field and certification level, then answer 10 randomized multiple-choice questions from a built-in question bank.

The app is designed to be deployed on **Vercel** and uses the **Anthropic API** (via a server-side proxy route) for optional AI-generated questions — though the AI mode was removed in the latest commit and currently only the question bank mode remains.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14.2.5 (Pages Router) |
| UI | React 18, plain CSS (`styles/globals.css`) |
| Fonts | Noto Sans JP + DM Mono (Google Fonts) |
| API | Anthropic Claude API (`claude-haiku-4-5-20251001`) |
| Storage | `localStorage` (quiz history, key: `quiz_hist_v5`) |
| Deploy target | Vercel |

No TypeScript, no component library, no testing framework, no linter config.

---

## File Structure

```
gino-quiz/
├── pages/
│   ├── index.js          # Entire app UI — single-page SPA with page state machine
│   ├── _app.js           # Next.js app wrapper (minimal)
│   └── api/
│       └── generate.js   # Server-side Anthropic API proxy
├── styles/
│   └── globals.css       # All styles (dark theme, CSS custom properties)
├── next.config.js        # reactStrictMode: true, nothing else
├── package.json          # scripts: dev / build / start
├── .env.local.example    # Template: ANTHROPIC_API_KEY=sk-ant-...
└── .gitignore
```

---

## Architecture: `pages/index.js`

The entire UI lives in one file (~460 lines). The app is a **state machine** driven by a `page` state variable:

```
"top" → "quiz" → "result"
         ↓
      "history"
```

### Key State Variables

| Variable | Purpose |
|---|---|
| `page` | Current screen: `"top"`, `"quiz"`, `"result"`, `"history"` |
| `field` | Selected field ID: `"die"`, `"mold"`, `"forge"`, `"surf"` |
| `level` | Selected level: `"1"` (Advanced) or `"2"` (Standard) |
| `questions` | Array of 10 shuffled questions for the current session |
| `qi` | Current question index |
| `answered` | Index of the selected answer (`null` if not yet answered) |
| `scores` | Boolean array of correct/incorrect per question |
| `elapsed` | Timer in seconds (increments every second during quiz) |
| `history` | Session history array loaded from/saved to localStorage |

### Question Bank (`QB`)

All questions are hard-coded in `QB` at the top of `index.js`. Structure:

```js
QB = {
  die:  { "1": [...questions], "2": [...questions] },  // ダイカスト
  mold: { "1": [...questions], "2": [...questions] },  // 成形
  forge:{ "1": [...questions], "2": [...questions] },  // 鍛造
  surf: { "1": [...questions], "2": [...questions] },  // 表面処理
}
```

Each question object:
```js
{
  type: "knowledge" | "calc",
  q: "問題文",
  choices: ["A", "B", "C", "D"],  // shuffled at display time
  rawAnswer: "正解の選択肢テキスト",
  explanation: "解説",
  pitfall: "間違えやすいポイント",
}
```

`rawAnswer` stores the correct answer text; `shuffleChoices()` shuffles the choices and maps to a numeric `answer` index at quiz start. **Never store the answer as a fixed index in `QB`** — always use `rawAnswer`.

### `shuffleChoices(q)`

Security-critical function. Randomizes choice order and sets `q.answer` to the new index of the correct answer. Called via `shuffle(bank).slice(0, 10).map(shuffleChoices)` on quiz start.

---

## API Route: `pages/api/generate.js`

Server-side proxy that keeps `ANTHROPIC_API_KEY` off the client. Validates:
- Method must be POST
- `prompt` must be a non-empty string ≤ 3000 chars

Calls `https://api.anthropic.com/v1/messages` with model `claude-haiku-4-5-20251001` and returns the raw response JSON.

> Note: The AI generation UI was removed from the frontend in the latest commit. This route still exists but is currently unused by the UI.

---

## Styling Conventions (`styles/globals.css`)

- **Dark theme only** — background `#1c1f26`, no light mode
- CSS custom properties on `:root` for all colors:
  - `--bg`, `--bg2`, `--bg3` — layered backgrounds
  - `--text`, `--text-sub`, `--text-dim` — text hierarchy
  - `--acc` (blue-grey), `--ok` (green), `--ng` (red), `--warn` (amber), `--calc` (purple) — semantic colors
- Two fonts: `Noto Sans JP` (body, weight 300/400/500/700) and `DM Mono` (code/labels, applied via `.mono` class)
- Max content width: `680px` centered with `.wrap`
- No CSS modules, no Tailwind — all classes are global BEM-ish names

---

## Development Workflow

### Local setup

```bash
npm install
cp .env.local.example .env.local
# Edit .env.local and add your ANTHROPIC_API_KEY
npm run dev
# → http://localhost:3000
```

Node.js v18+ required.

### Build & deploy

```bash
npm run build   # Next.js production build
npm start       # Start production server locally
```

Deploy to Vercel: connect GitHub repo, add `ANTHROPIC_API_KEY` environment variable, deploy.

### Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | For API route | Anthropic API key (`sk-ant-...`) |

Without the API key, the `/api/generate` route returns a 500 error, but the question bank quiz works without it.

---

## Key Conventions

- **No TypeScript** — plain JS throughout
- **No test suite** — manual testing only
- **All UI in one file** — `pages/index.js` is intentionally a single large file; do not split without good reason
- **Questions are hard-coded** — add new questions directly to the `QB` object in `index.js`
- **`rawAnswer` not `answer`** — question bank entries use `rawAnswer` (text); numeric `answer` index is computed at runtime by `shuffleChoices()`
- **localStorage key is versioned** — current key is `quiz_hist_v5`; increment if the stored schema changes
- **No `window.confirm`** — use the `<ConfirmDialog>` component instead (already implemented)
- **SSR safety** — always guard `localStorage` and `window` access with `typeof window === "undefined"` checks or inside `useEffect`
- **Question count** — each quiz session always draws exactly 10 questions (or all available if fewer than 10)

---

## Adding Questions

Add entries to the appropriate `QB[field][level]` array in `pages/index.js`:

```js
{
  type: "knowledge",           // or "calc" for calculation problems
  q: "問題文をここに書く。",
  choices: [
    "誤りの選択肢1",
    "正解の選択肢",
    "誤りの選択肢2",
    "誤りの選択肢3",
  ],
  rawAnswer: "正解の選択肢",   // must exactly match one of the choices strings
  explanation: "解説テキスト。",
  pitfall: "間違えやすいポイント。",
}
```

Order of `choices` does not matter — they are shuffled at runtime.
