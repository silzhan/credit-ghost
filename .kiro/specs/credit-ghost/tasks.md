# Credit Ghost — Tasks

Checked off as built and verified 2026-12-02. Each task maps to the requirements in `requirements.md`.

- [x] 1. Scaffold the project
  - [x] Create `index.html` (single file, inline CSS + JS, no external dependencies)
  - [x] Create `.kiro/specs/credit-ghost/{requirements,design,tasks}.md`
  - [x] Create `.kiro/steering/{product,tech}.md` and `.kiro/hooks/hooks.json`
  - [x] Create `README.md`, `LICENSE` (MIT), `.gitignore` (must NOT ignore `/.kiro`), `demo-script.md`
  - _Requirements: NFR1, NFR2_

- [x] 2. Data layer and persistence
  - [x] LocalStorage load/save under key `credit-ghost-offers-v1`
  - [x] Seed exactly 3 clearly-labelled SAMPLE offers on first run (5 days / 20 days / −3 days from seed day)
  - [x] Reload restores the same offers
  - _Requirements: R7, R10_

- [x] 3. Add / edit / delete
  - [x] Add form: provider, service/model, amount, unit, expiry, source URL, notes; required-field validation
  - [x] Edit populates the form, keeps id + createdAt, Cancel edit resets to Add mode
  - [x] Delete asks for confirmation, then removes the offer
  - _Requirements: R1, R2, R3_

- [x] 4. Dashboard and card states
  - [x] Counts: active / expiring in 7 days / expired, derived on every render
  - [x] Card states by days-left: healthy (green), expiring soon (amber + flicker), expired (grey + greyscale)
  - [x] Progress bar from createdAt to expiry, clamped 0–100%
  - [x] Days-left text, expiry date, source link, notes on each card
  - _Requirements: R4, R5_

- [x] 5. Search, filter, sort
  - [x] Search across provider / service / notes (case-insensitive)
  - [x] Filter All / Expiring soon / Expired
  - [x] Sort by expiry: soonest first (default) / latest first
  - [x] Empty state when nothing matches
  - _Requirements: R6_

- [x] 6. Export / import / delete expired
  - [x] Export downloads `credit-ghost-offers.json`
  - [x] Import validates JSON (array, provider + service + expiry per item), fills safe defaults, replaces list, reports count; invalid file shows an error and keeps current data
  - [x] Delete expired counts first, confirms, removes only expired offers
  - [x] Reset to sample data (with confirmation)
  - _Requirements: R8, R9, R10_

- [x] 7. Design and polish (Costume Contest)
  - [x] Dark spooky theme, pumpkin orange, floating ghost, flicker animation
  - [x] Mobile-friendly layout (single-column form under 640px, responsive grid)
  - [x] English UI; Chinese provider names allowed in data only
  - _Requirements: NFR4, NFR5, NFR6_

- [x] 8. Verify locally
  - [x] Serve with `python3 -m http.server`, open `index.html`
  - [x] Exercise every button; check no console errors; check no external dependencies
  - [x] Confirm `.gitignore` does not ignore `/.kiro`
  - _Requirements: NFR3_

## Not done (out of scope for this task — left for the parent agent / user)
- [ ] Create a GitHub repo and push this folder (must include `/.kiro` at the root)
- [ ] Deploy to GitHub Pages and note the public app URL
- [ ] Record the <3 min YouTube demo video (outline in `demo-script.md`)
- [ ] Post the Social Blitz X post and the blog post, and add their URLs to the Devpost submission
- [ ] Submit to Devpost (Kiroween 2026) before 2026-12-05 06:00 CST
