# Credit Ghost — Demo video script (< 3 minutes)

Target: under 3 minutes, public on YouTube, shows the project running on its intended device (a browser). No copyrighted music, no third-party trademarks beyond naming the providers in the sample data.

## 0:00–0:20 — Hook (20s)
- Show the header: "Free AI credits expire silently."
- Point at the dashboard: 2 active, 1 expiring in 7 days, 1 expired.
- One line: "Credit Ghost watches your credits, warns you before they die, and helps you bury the expired ones."

## 0:20–0:50 — The three ghost states (30s)
- Scroll the three sample cards. Say each is labelled SAMPLE — demo data only.
- Healthy card (green, 20 days left). Expiring-soon card (amber, flickering, 5 days left). Expired card (grey, dimmed, expired 3 days ago).
- Point at the progress bar on a card: time elapsed to expiry.

## 0:50–1:30 — Add, edit, search (40s)
- Add a new offer live: provider, service, amount, expiry date in ~10 days. Save — it appears, dashboard count goes up.
- Click Edit on it, change the amount, save.
- Type in search, switch the filter to "Expiring soon", change sort to "latest first". Show the list updating.

## 1:30–2:10 — Persistence, export, delete expired (40s)
- Reload the page: the added offer is still there (LocalStorage).
- Click Export JSON — a file downloads.
- Click Delete expired — confirm — the grey expired card disappears, the expired count drops to 0.

## 2:10–2:45 — How Kiro was used (35s)
- Open the repo in the editor / file list: show `.kiro/specs/credit-ghost/` (requirements, design, tasks), `.kiro/steering/` (product, tech), `.kiro/hooks/hooks.json`.
- Say, in one breath: "Spec-driven development — the spec came first, then the build. Steering set the rules: one static file, no external dependencies, LocalStorage only. Hooks declare the on-save checks. MCP was not used, so it's not claimed."

## 2:45–2:55 — Close (10s)
- Back to the app. One line: "Credit Ghost — built with Kiro for Kiroween 2026, Costume Contest. Link in the description."

## Checklist before uploading
- [ ] Video < 3:00, public on YouTube
- [ ] Shows the app actually running (not just slides)
- [ ] No copyrighted music
- [ ] Description contains the GitHub repo URL and the deployed app URL
