# Tech steering — Credit Ghost

## Stack (hard constraints)
- Single static page: `index.html` only. No build step, no bundler, no framework, no backend, no API keys.
- Inline CSS + JS in that one file. System font stack only.
- No external dependencies: no CDN scripts, no webfonts, no external images, no network calls at runtime. The app must work offline after download and on GitHub Pages as-is.
- Storage: browser LocalStorage only, key `credit-ghost-offers-v1`. No cookies, no server, no data leaves the browser.

## Code rules
- One IIFE, `"use strict"`, no global leakage.
- Escape all user-supplied text before inserting it into the DOM (provider, service, notes, source URL).
- Every state change goes through save-then-render so the dashboard, list and storage never disagree.
- Dates are compared at local midnight; days-left is `ceil((expiry − today) / 86400000)`.
- Destructive actions (delete one offer, delete expired, reset to sample data) always ask for confirmation first.
- Import must validate before replacing data; a bad file must never wipe the current list.

## Kiro evidence rules
- Specs live in `.kiro/specs/credit-ghost/` and must match the built features — do not list features that are not in the app.
- Steering lives in `.kiro/steering/` (`product.md`, `tech.md`).
- Hooks live in `.kiro/hooks/hooks.json` — a declared workflow only; never claim it ran automatically if it did not.
- MCP: not used. Do not create `mcp.json` and do not claim MCP anywhere.
- `.gitignore` must never ignore `/.kiro` — the `.kiro` directory is required submission evidence and must be committed to the repo.
