# Office Days Tracker

A small, installable app (PWA) for tracking which days you went to the office and which you worked from home. Mark days on a calendar, see office-day totals per **month, quarter and year**, and move your data between devices with CSV.

- Works on Android and iOS (and any desktop browser), installable to the home screen
- Works offline after the first load
- No account, no server, no tracking: all data stays on your device
- No build step and no dependencies: plain HTML, CSS and JavaScript

---

## Features

| Feature | What it does |
|---|---|
| Calendar | Month grid (Mon–Sun). Colour-coded: Office (blue), WFH (orange), Leave/Holiday (grey, struck through), Auto WFH (light orange). Today has an outline; weekends are dimmed. |
| Tap to mark | Tap any date and choose Office, WFH, Leave/Holiday, or Clear. |
| Today toggle | One WFH ⇄ Office toggle at the top flips today. Hidden on Saturday and Sunday (weekends can still be marked from the calendar). |
| Auto-WFH | Optional. Unmarked Mon–Fri days count as WFH, so you only mark the days you went in. |
| Totals | Month / Quarter / Year tabs show office days (large number), WFH days, leave days, office share, and a split bar. The Year view adds a 12-month bar chart. |
| Fiscal year | Quarters and the year can follow **Jan–Dec** or **Apr–Mar**. |
| CSV export / import | Back up your marked days or move them to another device. |
| Dark mode | Follows the device setting; the 🌓 button overrides it for the session. |

---

## Usage

### Daily use
1. Open the app. On a weekday the **Today** card shows a toggle. Slide it to **Office** on days you go in.
2. To fix or add any other day, tap it on the calendar and pick a status.
3. Use the **‹ ›** arrows to change month. Tap the month title to jump back to the current month.

### Reading the totals
- Choose **Month**, **Quarter** or **Year**. The period shown follows the month you're viewing on the calendar.
- The big number is office days. The cards below show WFH, Leave and office share (office ÷ (office + WFH)).
- Leave/Holiday days are counted separately and are **not** part of the office-share percentage.

### Auto-WFH
- When on (default), every **past or current weekday** with no mark counts as WFH. Future days are never auto-filled.
- Auto-filling starts from the **first day of the month of your earliest marked entry** (or the current month if you haven't marked anything). Months before that are left empty.
- Auto days appear in a lighter orange. Marking a day yourself overrides it.
- Public holidays that fall on weekdays should be marked **Leave/Holiday** so they aren't counted as WFH.
- Using **Clear** on a past weekday removes your mark, so it falls back to auto-WFH (if on).
- Turn the switch off to count only the days you marked explicitly.

### Fiscal year
Under the totals, **Quarters & year** switches between **Jan–Dec** and **Apr–Mar**. Quarter labels change with it (for example `FY Q3 · Oct–Dec 2026`).

### Export and import (CSV)
- **Export CSV** saves `office-days-YYYY-MM-DD.csv`. On phones that support file sharing you get the share sheet (Save to Files, send to yourself); otherwise the browser downloads it.
- **Import CSV** reads a file and **merges** it into the existing data. If a date is already marked, the imported value replaces it. Nothing else is deleted.
- Only days **you marked** are exported. Auto-WFH days are derived, not stored. Settings (auto-WFH switch, fiscal-year choice) are not exported; set them again on the new device.

File format:

```csv
date,status
2026-10-07,office
2026-10-08,wfh
2026-10-09,leave
```

Import is forgiving:
- Separators: comma, semicolon or tab
- Header row optional; a UTF-8 BOM is ignored
- Status is case-insensitive and accepts `office`/`o`, `wfh`/`w`/`home`, `leave`/`l`/`holiday`
- Rows with an invalid date (such as `2026-02-30`) or unknown status are skipped, and the app reports how many were imported and skipped

You can also edit the CSV in Excel/Sheets or write one by hand.

---

## Install

The app must be served over **HTTPS** (or `localhost`) for installation and offline support.

- **Android (Chrome):** menu → *Install app* / *Add to Home screen*
- **iPhone (Safari):** Share → *Add to Home Screen*
- **Desktop (Chrome/Edge):** install icon in the address bar

### Deploy on GitHub Pages
1. Put the files in the **root** of a repository (`index.html` must be at the top level, not in a subfolder).
2. **Settings → Pages →** Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`. Save.
3. The app is live at `https://<username>.github.io/<repo>/` within a minute or two.

All paths in the app are relative, so it works under a repository sub-path without changes. Any static host (Netlify, Cloudflare Pages, etc.) also works.

### Run locally
```bash
python3 -m http.server 8000      # then open http://localhost:8000
```

### Updating a deployed copy
The service worker caches files **cache-first**, so installed copies keep the old version until the cache name changes. After editing any file, bump the version in `sw.js`:

```js
const CACHE = "office-days-v4";   // was v3
```

Installed apps pick up the new version on their next open (close and reopen once if it still looks old).

---

## Project structure

```
.
├── index.html        # the whole app: markup, CSS and JavaScript
├── manifest.json     # PWA metadata (name, icons, display mode, colours)
├── sw.js             # service worker: offline cache
├── icons/
│   ├── icon-180.png  # iOS home-screen icon
│   ├── icon-192.png  # Android / favicon
│   └── icon-512.png  # Android splash / maskable
└── README.md
```

---

## Architecture

The app is a single-page, framework-free PWA. There is no backend: everything runs in the browser.

```
┌──────────────────────────── Browser / installed app ───────────────────────────┐
│                                                                                │
│  index.html                                                                    │
│  ┌──────────────┐   events    ┌──────────────────┐   read/write   ┌─────────┐  │
│  │  UI (DOM)    │ ──────────► │  State + logic   │ ─────────────► │ local   │  │
│  │ calendar,    │             │  data{}, settings│                │ Storage │  │
│  │ toggle,      │ ◄────────── │  eff(), count()  │ ◄───────────── │         │  │
│  │ stats, sheet │   render*() └──────────────────┘                └─────────┘  │
│  └──────────────┘                    ▲                                          │
│                                      │ import / export                          │
│                                 CSV file (user)                                 │
│                                                                                │
│  manifest.json ── installability        sw.js ── cache-first offline shell     │
└────────────────────────────────────────────────────────────────────────────────┘
```

### Data model
Two `localStorage` keys, both JSON:

| Key | Shape | Notes |
|---|---|---|
| `office_tracker_v1` | `{ "2026-10-07": "o", "2026-10-08": "w", "2026-10-09": "l" }` | Only **explicitly marked** days. `o` = office, `w` = WFH, `l` = leave. Dates are local `YYYY-MM-DD`. |
| `office_tracker_settings` | `{ "fy": 0, "auto": true }` | `fy`: `0` = Jan–Dec, `3` = Apr–Mar. `auto`: auto-WFH on/off. |

Storing only marked days keeps the data small and makes auto-WFH reversible: it is computed, never written.

Dates are plain local-time strings, so keys sort correctly as text and there are no time-zone conversions. The "today" key is recomputed when the app returns to the foreground.

### Core logic (in `index.html`)
- **`eff(k, autoStart)`**: the *effective* status of a date. Returns the stored mark if there is one; otherwise `w` if auto-WFH is on, the date is today or earlier, on/after `autoStart`, and a weekday; otherwise empty.
- **`autoStart()`**: first day of the month of the earliest stored entry (or the current month).
- **`range()`**: start/end date and label for the selected period (month, quarter or year), taking the fiscal-year setting into account.
- **`count(start, end)`**: walks each day in the range, calls `eff`, and tallies office / WFH / leave. Counting by day (rather than summing stored entries) is what lets auto-WFH days count in the totals.
- **`render*()`**: `renderQuick` (today toggle), `renderCal` (calendar grid), `renderStats` (totals and chart), all called together by `renderAll()` after every change.
- **`setDay(k, v)`**: the single write path. Updates the data, saves to `localStorage`, re-renders.
- **`exportCsv()` / `importCsv(text)`**: build and parse the CSV described above.

State changes follow one loop: **event → `setDay` / settings change → `save()` → `renderAll()`**. The UI is re-rendered from state each time; there is no incremental DOM patching.

### Offline and install (`sw.js`, `manifest.json`)
- On install the service worker pre-caches the app shell (`index.html`, manifest, icons).
- Fetches are **cache-first**, so the app opens instantly and works offline.
- `skipWaiting()` and `clients.claim()` make a new version take over as soon as it is installed.
- Old caches are deleted on activation, keyed by the `CACHE` name.
- The manifest sets `display: standalone` (no browser bars), theme colours and the icons.

### Theming
Colours are CSS variables on `:root`. A `prefers-color-scheme: dark` block and a `data-theme` attribute (set by the 🌓 button) swap the palette. The theme button's choice is not persisted.

---

## Privacy and limitations

- **Local only.** Data lives in your browser's storage on that device. There is no sync between devices; use CSV to move data.
- **Data can be lost** if you clear site data, uninstall the app, or use a private window. Export a CSV now and then as a backup.
- iOS may clear storage for sites unused for a long time when they are not installed to the Home Screen. Installing the app avoids most of this.
- Weekends and weekday holidays are not special-cased beyond what is described above; mark holidays as Leave.
- Calendar weeks start on Monday.

## Known issues

- `index.html` defines `exportCsv()` twice and has two export buttons (a header-style "Export data" card and the "Backup & transfer" card). JavaScript uses the **later** definition, so both buttons produce the `date,status` CSV; the "Export data" card's text still describes an older `Date, Day, Status, Entry` format. Removing the earlier card and function would clean this up.

## Tech

HTML5, CSS3 (variables, grid), vanilla JavaScript (ES5-style, no build), Web App Manifest, Service Worker, `localStorage`. No external libraries or network requests.
