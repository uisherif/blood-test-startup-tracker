# Redesign Gallery — 5 Concepts

Five complete visual redesigns of the Blood Test Startup Tracker, built as a
standalone static project. No build step, no dependencies — every page is plain
HTML/CSS/JS reading from a shared `data.js` (snapshot of `data/startups.json`
and `data/historical-data.json`).

**Open `index.html` in any browser to browse the gallery.**

| # | File | Concept | Signature idea |
|---|------|---------|----------------|
| 01 | `01-hemogram.html` | **Hemogram** — clinical lab terminal | Startups read like blood panels: each metric is an "analyte" with a reference-range bar and HIGH/NORMAL/LOW flags, under a live ECG trace |
| 02 | `02-broadsheet.html` | **The Vein Street Journal** — editorial broadsheet | Financial newspaper front page: valuation ticker, drop-cap lead story, leaderboard sidebar, company reports in Section B |
| 03 | `03-brutalist.html` | **Blood Money** — neo-brutalist trading cards | Collectible card deck with stat bars and rarity tiers; click any two cards for head-to-head VERSUS mode |
| 04 | `04-pulse.html` | **Pulse** — aurora glassmorphism | Computed 0–100 "Pulse Score" ring per company + valuation sparklines from real historical data |
| 05 | `05-specimen.html` | **Specimen** — Swiss bento grid | Tile size proportional to valuation, live sort controls, and a capital timeline of funding rounds |

To refresh the embedded data after `data/startups.json` changes, regenerate the
`DATA` constant at the top of `data.js` (same fields, compact keys).
