# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Starter project for a Claude Code course: a React expense tracker that **intentionally** ships with a bug, poor UI, and messy code, meant to be fixed incrementally. Expect to refactor rather than preserve existing patterns.

## Commands

```bash
npm install       # required first; `vite: command not found` means this was skipped
npm run dev       # Vite dev server at http://localhost:5173
npm run build     # production build to dist/
npm run preview   # serve the built dist/
npm run lint      # ESLint (flat config, eslint.config.js)
```

There is no test framework configured.

## Architecture

- React 19 + Vite 7, plain JavaScript (JSX, no TypeScript), ES modules.
- Entry: `index.html` → `src/main.jsx` (renders `<App />` in `StrictMode`) → `src/App.jsx`.
- `src/App.jsx` owns all state: the transaction list (seeded with hardcoded sample data), add-transaction form state, and filter state (type/category). It renders the form and table itself and passes `transactions` down to child components. No persistence — data resets on reload.
- `src/Summary.jsx` derives and displays the income/expenses/balance totals from the `transactions` prop.
- `src/formatCurrency.js` holds the shared USD formatter; keep non-component helpers in separate files so `react-refresh/only-export-components` stays happy.
- Styling is plain CSS: `src/index.css` (global) and `src/App.css` (app classes such as `.summary-card`, `.income-amount`, `.expense-amount`).
- Transaction shape: `{ id, description, amount: number, type: "income" | "expense", category, date: "YYYY-MM-DD" }`. Categories are a hardcoded array in `App.jsx`.

## Lint notes

- ESLint uses `eslint-plugin-react-hooks` and `eslint-plugin-react-refresh` (Vite preset).
- `no-unused-vars` ignores identifiers matching `^[A-Z_]` (constants/components).
