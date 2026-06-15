# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

技能士検定 Quiz (`gino-quiz` / `skill-quiz-app`) is a single-page Next.js web app for practicing Japanese national skill-certification exams (技能士検定) across four fields — ダイカスト (die casting), 成形 (molding), 鍛造 (forging), 表面処理 (surface treatment) — at 1級 and 2級 levels. It serves multiple-choice questions from a static bank, shows explanations, and records per-session results in `localStorage`. Deployed on Vercel.

## Commands

```bash
npm install        # Node.js v18+ required
npm run dev        # local dev server → http://localhost:3000
npm run build      # production build
npm run start      # serve production build
```

There is **no test runner, linter, or formatter** configured — `package.json` only defines `dev`, `build`, and `start`. Verify changes by running `npm run dev` (or `npm run build` to catch SSR/build errors).

## Architecture

This is a small **Next.js 14 Pages Router** app (not the App Router). Almost the entire application lives in three files:

- **`pages/index.js`** — the whole app: one `QuizApp` component plus all data and helpers. It is a state-machine UI driven by a single `page` state (`"top"` → `"quiz"` → `"result"`, plus `"history"`). There is no routing between pages; everything renders conditionally from `QuizApp`.
- **`pages/_app.js`** — minimal custom `App` that only imports global CSS.
- **`styles/globals.css`** — all styling (plain CSS with CSS custom properties for the dark theme). There are no CSS modules or component-scoped styles.

### Key concepts in `pages/index.js`

- **Question bank (`QB`)** — a hardcoded nested object `QB[field][level]` → array of question objects. This is the single source of truth for content; adding/editing questions means editing this object. Each question has `type` (`"knowledge"` | `"calc"`), `q`, `choices`, `rawAnswer` (the correct choice **text**), `explanation`, and optional `pitfall`.
- **Answer randomization** — `shuffleChoices()` shuffles each question's `choices` and recomputes `answer` as the index of `rawAnswer` in the shuffled array. The correct answer position is therefore never fixed; never rely on a hardcoded index. A run picks 10 random questions via `shuffle(bank).slice(0, 10)`.
- **History persistence** — sessions are stored in `localStorage` under the key `HIST_KEY` (`"quiz_hist_v5"`), capped at 100 records. `loadHist`/`saveHist` are SSR-safe (guard on `typeof window`); history is loaded in a `useEffect` after mount, never during render, to avoid hydration mismatches. **If you change the shape of a stored record, bump the version suffix in `HIST_KEY`.**
- **Timer** — a `setInterval` ref runs only while `page === "quiz"`.
- **No `window.confirm`/`alert`** — destructive actions (clearing history) use the in-app `ConfirmDialog` component instead.

### Stale AI-mode artifacts (important)

AI question generation was removed (commit "Remove AI mode — question bank only"). The app now uses the static bank exclusively, but some leftovers remain and may mislead:

- **`pages/api/generate.js`** — an orphaned API route that proxies to the Anthropic Messages API (`claude-haiku-4-5-20251001`) using `ANTHROPIC_API_KEY`. Nothing in `index.js` calls it anymore.
- **`README.md` and `.env.local.example`** still describe AI mode and the `ANTHROPIC_API_KEY` env var.
- **`globals.css`** still has `.mode-row` / `.mode-btn` styles, and `index.js` keeps an unused `"loading"` page branch.

If you reintroduce AI generation, `generate.js` is the intended server-side proxy (keeps the key off the client). Otherwise, treat these as dead code when reasoning about behavior.

## Conventions

- The UI and all content are in **Japanese**; keep user-facing strings, comments, and new questions in Japanese to match.
- Section dividers in `index.js` use full-width box-drawing comments (`// ─── 定数 ───`); follow the existing style when adding sections.
- Styling is via global CSS classes and CSS variables (`--bg`, `--acc`, `--ok`, `--ng`, `--calc`, etc.). Reuse existing variables/classes rather than introducing inline styles or new color literals.
