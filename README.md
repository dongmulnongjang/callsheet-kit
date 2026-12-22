# CallSheet Kit — Offline Call Sheet & Schedule Conflict Checker

**Type your scenes once. Get a conflict-checked shoot schedule, a one-page call sheet and print-ready PDFs — in your browser, offline.**

CallSheet Kit is a single offline HTML file for indie film crews, photo shoots, YouTube channels and podcast recordings. Add your scenes and people, set the crew call — every start/end time chains automatically, lunch drops in at the right boundary, talent call times are calculated for you, and nine automatic checks catch double-booked cast, double-booked locations, availability clashes, sunset overruns and more before shoot day.

- **No login. No upload. No subscription.** Everything runs in your browser tab.
- **Works offline** — one HTML file, no external scripts, fonts, images or network calls.
- **Free edition: 1 shoot day · 6 scenes · 8 crew & cast · one-page call sheet print.**
- **[CallSheet Kit Pro](https://csjcreative3.gumroad.com/l/callsheet-kit) — $24 one-time:** up to 60 scenes, 80 crew & cast, multi-day projects, drag reorder with instant re-timing, undo/redo, department filters, equipment checklist, 4 more print reports (+ bonus gear checklist), CSV exports, JSON backup / restore and a project library.

> Live demo (GitHub Pages): https://dongmulnongjang.github.io/callsheet-kit/
> Local: download `index.html` and double-click it. That's it.

---

## What it does

### The schedule engine
- **Main unit** shoots scene by scene in list order, starting at crew call.
- **2nd unit** (any scene set to unit “2nd unit”) gets its own lane that starts at crew call and runs **in parallel** — this is where double-booking happens.
- **Lunch** goes in at the first scene boundary that reaches your lunch target, or earlier if a scene would run more than 60 minutes past it. Both lanes break together.
- **Talent call** = first scene start − H&M prep minutes, never earlier than crew call. **Talent wrap** = end of their last scene that day.
- **Crew** are on the clock from crew call to estimated wrap.
- Change any duration, order, crew call, lunch target or cast member — everything recalculates instantly.

### The nine conflict checks

| Severity | Check | Trigger |
|---|---|---|
| **Blocking** | Talent double-booked | same cast member in two scenes whose times overlap |
| **Blocking** | Location double-booked | two overlapping scenes share the same location |
| **Blocking** | Talent not available yet | scene starts before the talent’s “available from” |
| **Blocking** | Talent hard-out overrun | scene ends after the talent’s “hard out” |
| **Warning** | Crew late arrival / early out | arrives after crew call, or leaves before wrap |
| **Warning** | Ext. day past sunset | an EXT DAY scene ends after sunset |
| **Warning** | Ext. night in daylight | an EXT NIGHT scene starts before sunset |
| **Warning** | Wrap past target | estimated wrap is later than the wrap target |
| **Warning** | Lunch / turnaround | lunch > 6 h after crew call, or < 10 h between days |

Every issue card explains the clash in plain language and suggests the fix (and the chips jump straight to the offending scene or person).

### The day timeline bar
A proportional bar for the whole day: main unit lane, 2nd unit lane, lunch block and red-conflict segments — plus the key-times strip (crew call · first shot · lunch · est. wrap · sunset · pages / runtime).

## Features (Free edition)

- **Sample project** to try in 10 seconds (all names fictional)
- **Schedule tab** — key times strip, issue panel, day timeline, timed scene cards with lunch row and 2nd-unit lane
- **Scenes tab** — editable scene table for the day (add / edit / delete, INT·EXT, DAY·NIGHT, Main / 2nd unit, pages, duration, cast)
- **Crew & Cast** — crew by department + talent with automatic call, on-set and wrap chips, availability clash flags
- **Edit details** — production fields, shoot-day times, sunrise / sunset, wrap target, weather, parking, nearest hospital, notes, 12/24-hour display
- **Print & Reports** — live paper preview + **Print / Save PDF** of the one-page Standard Call Sheet (Letter / A4, phone numbers toggle)
- **Undo-free simple flow** · **dark & light theme** · **autosave in this browser (localStorage)**
- 100% offline, single file, no external requests, no dead links

## Quick start

1. Open `index.html` in Chrome, Edge, Safari or Firefox.
2. Check the loaded sample (or press **Start blank project** in Guide).
3. Press **Edit details** → production title, date, crew call, lunch target, sunrise / sunset, wrap target → **Save details**.
4. Add scenes on **Scenes** (duration in minutes) and people on **Crew & Cast** (talent get call times automatically).
5. Read the issue panel, fix red items, then open **Print & Reports** → **Print / Save PDF** → choose *Save as PDF*.
   Need more scenes, multi-day, drag reorder and four more reports? [Get CallSheet Kit Pro](https://csjcreative3.gumroad.com/l/callsheet-kit).

### Printing tips
In the browser print dialog turn **Background graphics ON** and **Headers and footers OFF**, margins **Default**. Pick Letter or A4 in Print & Reports first — page size and margins follow it.

## Free vs Pro

| | Free | Pro — $24 one-time |
|---|---|---|
| Shoot days · scenes · crew & cast | 1 · 6 · 8 | 14 · 60 · 80 |
| Schedule engine, conflict checks, timeline bar | ✓ | ✓ |
| One-page Standard Call Sheet print / PDF | ✓ | ✓ |
| Drag reorder (≡ or ▲▼) with instant re-timing | — | ✓ |
| Undo / Redo (60 steps, Ctrl/⌘+Z) | — | ✓ |
| Department filters · equipment checklist | — | ✓ |
| Talent Call Cards · Scene Stripboard · Crew Contacts & Emergency Sheet · Equipment Checklist | — | ✓ |
| CSV exports (4 files) · JSON backup / restore · project library (20) | — | ✓ |

**Pro print reports:** ① Standard Call Sheet ② Talent Call Cards (2 per page) ③ Scene Stripboard ④ Crew Contacts & Emergency Sheet ⑤ Equipment Checklist (bonus).

[Get CallSheet Kit Pro →](https://csjcreative3.gumroad.com/l/callsheet-kit) — one HTML file, yours forever, no subscription.

## Privacy

- No account, no signup, no upload, no analytics, no external scripts or fonts.
- Your project is saved only in this browser's localStorage. Clearing browser data removes it — keep a JSON backup (Pro) or print your call sheet.
- Sample productions and names (LAST TRAIN HOME, Hana Yoon, …) are fictional example data — not a real crew roster.

## Notes & disclaimer

CallSheet Kit is a planning aid for producers, 1st ADs and solo creators. It is not affiliated with any studio, guild or union (StudioBinder, Wrapbook, Yamdu or others). The checks (6-hour lunch, 10-hour turnaround, sunset…) are practical guidelines, not legal or contractual advice — follow your own production's rules and local law. Rotations are suggestions: times are always yours to change.

## Deploy your own GitHub Pages copy (free)

1. Create a new **public** repository (e.g. `callsheet-kit`).
2. Upload `index.html` and this `README.md`.
3. Repository **Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save**.
4. Your free edition is live at `https://<your-github-username>.github.io/callsheet-kit/`.

Before publishing, set your Gumroad product URL in **one place**: the `var UPGRADE_URL = '…';` line inside `index.html` (it turns the upgrade modal's note into a real “Get CallSheet Kit Pro — $24 →” button). This copy is already set to the live Gumroad product page (https://csjcreative3.gumroad.com/l/callsheet-kit).

## Files

- `index.html` — Free edition (single file, offline) — the live demo
- `README.md` — this document
- `gumroad_cover_1280x720.png` — Gumroad cover

The Pro edition (`callsheet_pro.html`), its 3-page Quick Start PDF and the ZIP package are delivered by Gumroad after purchase: https://csjcreative3.gumroad.com/l/callsheet-kit

## License

The Free edition is free to use, including in your club, school or production. Do not resell or redistribute the Pro edition file (licensed to one production company). CallSheet Kit is an independent tool.

---

Built for indie film crews, photo shoots, YouTube channels and podcasters. Questions: [Gumroad](https://csjcreative3.gumroad.com/l/callsheet-kit).
