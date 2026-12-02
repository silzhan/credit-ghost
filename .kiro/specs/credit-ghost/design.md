# Credit Ghost — Design

## Architecture
Single file, no framework:
- `index.html` — structure (header, dashboard, form, toolbar, card grid), styling (`<style>`), and behaviour (`<script>`, one IIFE, `"use strict"`).
- No build step, no bundler, no backend, no API keys, no network calls at runtime. The only outbound links are user-supplied source URLs, opened in a new tab.

## Data model
Offer (plain JSON object, stored as an array in LocalStorage):
```json
{
  "id": "o-1730000000000",
  "provider": "Mistral",
  "service": "Vibe Pro",
  "amount": 30,
  "unit": "USD",
  "expiry": "2026-12-07",
  "source": "https://mistral.ai",
  "notes": "No card required.",
  "createdAt": "2026-12-02T07:00:00.000Z",
  "sample": false
}
```
- `id`: `o-<timestamp>` for user offers; `sample-1/2/3` for seeds.
- `expiry`: ISO date `YYYY-MM-DD`, compared at local midnight.
- `createdAt`: used as the start of the progress bar; import fills it if missing.
- `sample`: boolean, drives the "SAMPLE — demo data only" label.

Storage key: `credit-ghost-offers-v1`.

## State and rendering
- In-memory `offers` array is the source of truth; every mutation calls `save()` (LocalStorage) then `render()`.
- `render()` derives everything: dashboard counts, filtered/sorted/search list, card state, days-left text, progress percentage.
- Days-left: `ceil((expiry at 00:00 − today at 00:00) / 86400000)`.
  - `< 0` expired, `0–7` expiring soon, `> 7` healthy.
- Progress: `(now − createdAt) / (expiry − createdAt)`, clamped 0–100%. If the interval is invalid, 100%.
- Filter state: `all | soon | expired`; search string; sort `asc | desc` by expiry. All client-side, no reload.

## UI layout (top to bottom)
1. Header: floating CSS ghost (white ghost shape, `float` keyframes), title "Credit Ghost", one-line problem statement, Kiroween / Costume Contest pill.
2. Dashboard: 3 stat cards — Active (green), Expiring in 7 days (amber), Expired (grey).
3. Add/Edit form: 2-column grid on desktop, 1-column on mobile. Required fields marked `*`; native `required` + number/date validation.
4. Toolbar: search box, All / Expiring soon / Expired segmented buttons, sort select.
5. Actions row: Export JSON, Import JSON (hidden file input), Delete expired, Reset to sample data, transient status text (clears after 3s).
6. Card grid: responsive `repeat(auto-fill, minmax(280px, 1fr))`. Each card: state badge, SAMPLE label if applicable, provider, service, amount + unit, days-left + expiry date, progress bar, source link, notes, Edit / Delete buttons.
7. Empty state + footer disclaimer: sample data is demo only; verify real offers on official pages.

## Visual design
- Dark theme: `#0d0a14` background with purple radial glows, `#1e1533` cards, `#3a2d5e` borders.
- Accent: pumpkin orange `#ff8c1a` / `#ffb347` for amounts, primary button, links.
- State colours: green `#4ade80` healthy, amber `#fbbf24` soon (with `flicker` box-shadow animation), grey + `grayscale(.7)` + reduced opacity for expired.
- Typography: system font stack only — no webfonts, no external CSS.
- Mobile: form collapses to one column, stats shrink, grid stays one column on narrow screens.

## Kiro usage (how this was built)
- Spec-driven development: this spec (`requirements.md`, `design.md`, `tasks.md`) was written first; the app was built to match it, feature by feature.
- Steering: `.kiro/steering/product.md` (what the product is / is not) and `tech.md` (stack and hard constraints) guided every decision.
- Hooks: `.kiro/hooks/hooks.json` declares an on-save check (format/lint description). It is a declared workflow, not a claim of automated execution.
- Kiro IDE: used as the coding agent environment for the build.
- MCP: not used. No `mcp.json` is present and MCP is not claimed anywhere.
- No custom agents, no property-based testing, no Kiro Crew — not needed for this MVP, and not claimed.

## Verification plan
- Serve with `python3 -m http.server`, open in a browser, confirm: 3 sample cards (one of each state), counts 2 active / 1 soon / 1 expired, add/edit/delete, search/filter/sort, export/import, delete expired, reload persistence, no console errors.
- Check the file has no external `<link>` / `<script src>` / `@import` / webfont references.
