# Credit Ghost — Free AI Credit Haunt Manager

🎃 **Kiroween 2026 · Costume Contest**

Free AI credits expire silently. Credit Ghost tracks them before they die: add an offer, watch its ghost card change colour as the expiry date approaches, and bury the expired ones.

**Live demo:** _(add the GitHub Pages URL after deploying — see below)_
**Devpost:** Kiroween 2026 — https://kiroween.devpost.com/

## What it does

- **Add / edit / delete** a credit offer: provider, service/model, amount, unit (credits / tokens / USD / requests / months), expiry date, source URL, notes.
- **Dashboard counts:** active / expiring in 7 days / expired — always in sync.
- **Ghost cards by days-left:** healthy (green), expiring soon 0–7 days (amber + flicker animation), expired (grey, dimmed). Each card shows days left, expiry date, a progress bar to expiry, source link and notes.
- **Search, filter, sort:** search provider / service / notes; filter All / Expiring soon / Expired; sort by expiry (soonest or latest first).
- **LocalStorage persistence:** everything is saved in your browser. No account, no server, no data leaves your browser.
- **Export / import JSON:** download all offers, or import a JSON file (validated — a bad file never wipes your data).
- **Delete expired:** counts expired offers first, confirms, removes only those.
- **Sample data:** on first run it seeds 3 entries that cover all three states. Every seed is clearly labelled **SAMPLE — demo data only** and is never presented as a real offer.

## How to run locally

No build step, no install, no API keys.

```bash
# from this folder
python3 -m http.server 8000
# then open http://localhost:8000/
```

Or just double-click `index.html` — it works as a plain file, too (all CSS/JS is inline, no external dependencies).

## How to deploy to GitHub Pages

1. Create a **new public GitHub repo** (not GitLab/Bitbucket — Devpost requires GitHub) and push this whole folder, **including the `.kiro` directory at the root**. Check that `.gitignore` does not ignore `/.kiro`.
2. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch → branch `main`, folder `/ (root)` → Save.**
3. Wait a minute, then open the Pages URL (e.g. `https://<your-username>.github.io/<repo>/`). That is the working app URL for the Devpost submission.
4. Add an open-source license file — this repo already includes the MIT `LICENSE`; make sure GitHub detects it in the repo's About section.

## How Kiro was used

- **Kiro IDE** — the coding agent environment used to build the whole app.
- **Spec-driven development** — the spec was written first in `.kiro/specs/credit-ghost/` (`requirements.md`, `design.md`, `tasks.md`), and the app was built to match it feature by feature. The requirements list exactly the features that are in the app — nothing claimed that isn't built.
- **Steering** — `.kiro/steering/product.md` (what the product is / is not, the SAMPLE-data rule) and `.kiro/steering/tech.md` (single static file, no external dependencies, LocalStorage only, escape user input, confirm destructive actions).
- **Hooks** — `.kiro/hooks/hooks.json` declares on-save checks: verify `index.html` still has no external dependencies, verify the `.kiro` directory is not gitignored, and verify every seeded offer is labelled SAMPLE. These are declared workflows, not a claim of automated execution.
- **MCP: not used.** There is no `mcp.json` in this repo and MCP is not claimed. No custom agents, no Kiro Crew, no property-based testing were needed for this MVP, and none are claimed.

## Project structure

```
index.html                          # the whole app: HTML + inline CSS + JS
.kiro/
  specs/credit-ghost/
    requirements.md                 # what the app must do
    design.md                       # data model, layout, Kiro usage
    tasks.md                        # build checklist (done) + remaining submission steps
  steering/
    product.md                      # product scope and SAMPLE-data rule
    tech.md                         # stack and hard constraints
  hooks/hooks.json                  # declared on-save checks
README.md
LICENSE                             # MIT
.gitignore                          # does NOT ignore /.kiro
demo-script.md                      # <3 min YouTube demo outline
```

## Verification (done locally 2026-12-02)

Served with `python3 -m http.server` and exercised in a browser: 3 sample cards (one of each state), dashboard counts, add/edit/delete, search/filter/sort, export/import, delete expired, reload persistence — all working, no console errors, no external requests. See `demo-script.md` for the video outline.

## Disclaimer

Sample entries are demo data only. Always verify amounts, expiry dates and eligibility on the provider's official page before claiming any offer.
