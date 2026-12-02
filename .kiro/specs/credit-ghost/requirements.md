# Credit Ghost — Requirements

Project: Credit Ghost — Free AI Credit Haunt Manager
Hackathon: Kiroween 2026, Costume Contest
Status: Built 2026-12-02, for submission by 2026-12-04 14:00 PT / 2026-12-05 06:00 CST
Stack: single-page static web app, `index.html` only, inline CSS + JS, no build step, no backend, no API keys, no external dependencies.

## Problem
Free AI credits expire silently. People claim an offer, forget the expiry date, and lose the value. Credit Ghost tracks offers in one place and makes the expiry state visible at a glance.

## Users
One user, in their own browser. No account, no server, no data leaving the browser.

## Functional requirements

### R1 — Add an offer
- WHEN the user fills provider, service/model, amount, expiry date and submits the form, THEN a new offer card appears and is saved to LocalStorage.
- Required fields: provider, service/model, amount, expiry date.
- Optional fields: unit (credits / tokens / USD / requests / months), source URL, notes.
- Amount must be a number >= 0.

### R2 — Edit an offer
- WHEN the user clicks Edit on a card, THEN the form is populated with that offer, the title changes to "Edit offer", and saving updates the same offer (same id, original created date kept).
- WHEN the user clicks Cancel edit, THEN the form resets to Add mode.

### R3 — Delete an offer
- WHEN the user clicks Delete and confirms, THEN the offer is removed from the list and from LocalStorage.

### R4 — Dashboard counts
- The dashboard shows three counts, always in sync with the stored offers:
  - Active = offers not expired
  - Expiring in 7 days = offers with 0–7 days left
  - Expired = offers with days left < 0

### R5 — Card states by days-left
- Healthy (more than 7 days left): green accent, green progress bar.
- Expiring soon (0–7 days left): amber accent, flicker animation, amber progress bar, "EXPIRING SOON" badge.
- Expired (days left < 0): grey, dimmed / greyscale, "EXPIRED" badge, red days text.
- Each card shows provider, service/model, amount + unit, days-left text, expiry date, a progress bar (time elapsed from creation to expiry), source link if present, and notes if present.

### R6 — Search, filter, sort
- Search matches provider, service, or notes (case-insensitive).
- Filter: All / Expiring soon / Expired.
- Sort: by expiry date, soonest first (default) or latest first.
- An empty state is shown when no offers match.

### R7 — Persistence
- All offers persist in LocalStorage under key `credit-ghost-offers-v1`.
- Reloading the page restores the same offers.

### R8 — Export / import JSON
- Export downloads `credit-ghost-offers.json` containing all offers.
- Import reads a JSON file, validates it is an array with provider, service and expiry on each item, fills missing ids / amounts / units / created dates with safe defaults, replaces the current list, and reports how many offers were imported.
- Import of an invalid JSON file shows an error and does not wipe the current list.

### R9 — Delete expired
- WHEN the user clicks "Delete expired", THEN the app reports how many expired offers exist; if none, it reports that; if there are some, it asks for confirmation and then removes only the expired offers.

### R10 — Sample data
- On first run (no LocalStorage data), the app seeds exactly 3 entries.
- Every seed entry is clearly labelled SAMPLE in the card and in its notes ("SAMPLE DATA — not a real offer"), so invented offers are never presented as real.
- The three seeds deliberately cover all three states: one expiring in 5 days, one healthy in 20 days, one expired 3 days ago (dates computed relative to the seed day).
- "Reset to sample data" replaces the current list with those 3 seeds, after confirmation.

## Non-functional requirements
- NFR1: Runs from `index.html` with no build step; deployable to GitHub Pages as a static site.
- NFR2: No external dependencies — system fonts, inline CSS/JS only — so it works offline after download.
- NFR3: No console errors on load or on any button action.
- NFR4: Mobile-friendly (single-column form and responsive card grid under 640px).
- NFR5: UI in English (Devpost submission must be in English); Chinese provider names are allowed inside data values.
- NFR6: Costume Contest theme — dark spooky design, pumpkin orange, ghost animation, polished cards.

## Out of scope (deliberately not built)
- No backend, accounts, or sync.
- No live fetching of real offers or prices.
- No notifications / email reminders.
- No MCP integration (not used; no `mcp.json` is claimed).
