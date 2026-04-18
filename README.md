# Atlas — A Quiet Routine

A single-page, offline-first career growth & routine planner designed for a senior software engineer.

Everything runs in your browser. Nothing goes to a server. Your data is yours.

---

<img width="1615" height="908" alt="image" src="https://github.com/user-attachments/assets/f02af7d2-3b66-4049-a019-6beec490bba1" />

---

## Contents

- [What it is](#what-it-is)
- [Quick start](#quick-start)
- [The four views](#the-four-views)
- [Editing your day](#editing-your-day)
- [Storage — how your data is saved](#storage--how-your-data-is-saved)
- [Export & import](#export--import)
- [Dark theme](#dark-theme)
- [Templates — reshape your default day](#templates--reshape-your-default-day)
- [Keyboard & interaction notes](#keyboard--interaction-notes)
- [Tech stack](#tech-stack)
- [File structure](#file-structure)
- [Data format reference](#data-format-reference)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Design philosophy](#design-philosophy)

---

## What it is

Atlas is a **single HTML file** that gives you a personalized daily, weekly, monthly, and annual planner. It opens with a sensible default routine built around four priorities, in this order:

1. **Health & energy** — sleep, exercise, movement, food
2. **Balance** — work, growth, family, self
3. **AI & skills** — the growth plan for staying relevant
4. **Visibility & voice** — writing, speaking, mentoring

The default plan is tuned for a remote / hybrid senior engineer working on Indian Standard Time, from 6:00 AM wake to midnight sleep. Everything is editable — the defaults are a starting point, not a cage.

---

## Quick start

1. Download `atlas-routine-planner.html`.
2. Double-click the file to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. That's it. The app loads with a full default routine for today.

No installation. No server. No account. No internet needed after the first load (fonts cache locally).

For the best experience — especially the optional folder sync — use Chrome or Edge.

---

## The four views

Navigate with the tab bar at the top.

### 01 — Today
Your full-day timeline from 6 AM to midnight, block by block. Each block shows:
- Start time and duration
- A label and a note (both inline-editable)
- A category tag (Health, Peace, Work, Growth, Family, Self)
- A completion circle

The current time block glows sage green automatically and refreshes every minute. The sidebar tracks the *shape* of your day — how many hours went to health, deep work, growth, and self/family.

### 02 — This Week
A 7-day grid showing anchor blocks (health, growth, family) for each day. Click any day to jump to its detail view. Below the grid: your weekly intentions — five default commitments you can edit or add to.

### 03 — This Month
A calendar grid where each day cell shows a dot for every completed block — a quiet visual of momentum. A monthly theme textarea sits alongside your monthly intentions.

### 04 — The Year
Four pillars based on your priorities: Health & Energy, Balance, AI & Skills, Visibility & Voice. Each pillar has its own editable list of annual intentions, plus a single-line *annual theme* that sets the north star for the year.

### 05 — Settings
Storage controls, export/import, template editors, and reset.

---

## Editing your day

Atlas is built for **effortless, in-place editing**.

### Change a block label or note
Click directly on the text. Type. Click away — it saves.

### Check off a block
Click the circle on the right side of a block. Completed blocks fade and strike through, and the "Today's Shape" panel updates in real time.

### Add a block
Click the `+` button in the day header, or the dashed "add a new block" bar at the bottom of the timeline. A modal asks for start time, end time, label, note, and category.

### Delete a block
Hover a block to reveal the `×` button on the right.

### Jump between days
Use the `‹` and `›` arrows in the day header. Click `◆` to snap back to today. You can plan weeks ahead or review past days — they're all editable.

### Navigate weeks and months
Same controls on the Week and Month headers. Click any day cell in the Week or Month grid to open that day.

### Set the tone for today
The "Intention for today" panel in the sidebar is a freeform textarea. Type whatever grounds you for the day — it autosaves.

---

## Storage — how your data is saved

Atlas uses **two storage layers**, picked during the initial conversation:

### 1. IndexedDB (always on)
A structured browser-local database that stores everything automatically. Every edit you make is persisted within milliseconds. Your data survives browser restarts and stays on your machine. Data is sandboxed per-browser and per-domain — opening the HTML from a different folder path may start a fresh store.

### 2. File System Access API — folder sync (optional)
For Chrome and Edge users who want real JSON files on disk.

**How to enable:**
1. Go to Settings → **Folder sync** card
2. Click **Choose folder** and pick any folder on your computer
3. Grant read/write permission when prompted

Once linked, Atlas writes live JSON files to your folder as you edit, organized like this:

```
your-chosen-folder/
├── atlas-index.json                    ← full rollup, rewritten on each sync
├── 2026/
│   ├── 04/
│   │   ├── 18.json
│   │   ├── 19.json
│   │   └── ...
│   ├── 05/
│   │   └── ...
│   └── ...
└── 2027/
    └── ...
```

Each `DD.json` contains the full day record — blocks, intention, completion state. You can open these files with any text editor or process them with scripts.

**Browser permission note:** the File System Access API requires you to re-link the folder in each new browser session — this is a security restriction, not an Atlas limitation. The app remembers the folder *name* but the actual access handle needs user consent each time.

**Falling back:** Firefox and Safari don't support the File System Access API. You'll see "Your browser does not support folder sync" if you try to link a folder. Use **Export / import** instead (works everywhere).

---

## Export & import

Even with folder sync, you'll sometimes want a single JSON file — to move data between machines, to share a template, or to back up a specific period. Atlas gives you both granular and bulk options.

### Exporting specific scopes

In Settings → **Export & import**, you'll find four scope cards with native date pickers:

| Scope | Picker | Filename pattern |
|---|---|---|
| Daily | Date picker | `atlas-day-2026-04-18_2026-04-18T18-30-45.json` |
| Weekly | Week picker (ISO) | `atlas-week-2026-W16_2026-04-18T18-30-45.json` |
| Monthly | Month picker | `atlas-month-2026-04_2026-04-18T18-30-45.json` |
| Annual | Year number input | `atlas-year-2026_2026-04-18T18-30-45.json` |
| Full backup | — | `atlas-backup-all_2026-04-18T18-30-45.json` |

Every filename has a trailing **ISO 8601 timestamp** (with colons replaced by dashes for filesystem safety), so files never overwrite each other. Pick any date — past, present, or future — and export that scope.

### Quick export buttons

Each view (Day, Week, Month, Year) has a small `↓ JSON` pill in its header. One click exports whatever scope you're currently viewing — no need to navigate to Settings.

### Importing with a review step

Click **Import JSON file…** in Settings → pick any previously exported Atlas file. Instead of importing blindly, Atlas opens a **review modal** that shows:

- The file's detected scope (day / week / month / year / all)
- When it was originally exported
- Every item inside, grouped by type
- Which items would **overwrite** existing data (flagged in rust)
- Human-readable item labels (e.g. *"Sun · Mar 14 · 19 blocks"*)

Four quick-select modes at the top of the modal:

- **Select all** — import everything
- **Select none** — start empty and pick manually
- **New only** — import only items you don't have yet (safe merge)
- **Existing only** — only overwrite what you already have (useful for pulling in edits)

By default, **new items are pre-selected** and existing items are unchecked. Nothing is written until you click *Import selected*.

This means you can drop a full annual backup and cherry-pick just a few specific days out of it without restoring the rest.

---

## Dark theme

A toggle lives in the top-right meta strip (moon / sun icon). Click to flip between light and dark.

- On first load, Atlas follows your OS preference via `prefers-color-scheme`
- Your choice persists via both `localStorage` (no flash on reload) and IndexedDB (survives export/import)
- The dark palette uses a warm charcoal `#17140F` with softened cream ink — not pure black on white — because this is a tool for late-night journaling too

---

## Templates — reshape your default day

The default weekday and weekend routines are starting points. To change what a *fresh* day looks like for you going forward:

1. Go to **Settings → Defaults**
2. Click **Edit weekday template** or **Edit weekend template**
3. A prompt opens with the template as JSON — edit freely (add / remove / rename blocks, change times)
4. Save

From that moment on, every new day the app generates uses your template. Existing days are unchanged.

**Reset today to template** regenerates your current day from the template, wiping any customizations you made to that specific day. Useful when you've drifted far from your default and want a fresh start.

---

## Keyboard & interaction notes

- **Inline editing**: click any text field and type. Changes save on blur or Enter.
- **Text areas** (intention, themes): auto-save on every keystroke.
- **Modals**: click outside or press the Cancel button to dismiss.
- **Hover to reveal**: delete buttons on blocks appear on hover to reduce visual noise.
- **Mobile**: the layout reflows to a single column; sidebars stack below the main content.

---

## Tech stack

- **Runtime**: Pure client-side HTML + CSS + vanilla JavaScript. No build step, no framework, no bundler.
- **Typography**: Fraunces (serif display), Work Sans (sans body), JetBrains Mono (mono), loaded from Google Fonts.
- **Storage**: IndexedDB (primary) + File System Access API (optional, Chromium-only).
- **Theme**: CSS custom properties, toggled via `html[data-theme="dark"]`.
- **Dependencies**: None. One file, zero network requests after initial font cache.

---

## File structure

Everything is one file: `atlas-routine-planner.html`.

Internally, it's structured as:

```
<head>
  <style>  — all CSS, design tokens, dark theme
</head>
<body>
  <header>        — masthead, today's date, storage badge, theme toggle
  <nav>           — 5 tabs
  <section>       — day view
  <section>       — week view
  <section>       — month view
  <section>       — year view
  <section>       — settings view
  <modal>         — add/edit block
  <modal>         — import preview
  <toast>         — notifications
  <script>        — all logic
</body>
```

IndexedDB schema uses 6 object stores:

| Store | Key | Value |
|---|---|---|
| `days` | `YYYY-MM-DD` | `{ date, blocks[], intention, createdAt, updatedAt }` |
| `weeks` | `YYYY-Www` | `{ key, goals[] }` |
| `months` | `YYYY-MM` | `{ key, theme, goals[] }` |
| `years` | `YYYY` | `{ key, theme, health[], balance[], growth[], visibility[] }` |
| `templates` | `weekday` \| `weekend` | `[ { start, end, label, note, cat } ]` |
| `meta` | string | misc settings (theme, rootFolderName) |

---

## Data format reference

A day JSON looks like this:

```json
{
  "date": "2026-04-18",
  "blocks": [
    {
      "id": "8f2c9e1a-...",
      "start": "06:00",
      "end": "06:20",
      "label": "Wake · hydrate · no phone",
      "note": "Warm water, open the window",
      "cat": "peace",
      "done": false
    }
  ],
  "intention": "Move slow, think clearly.",
  "createdAt": 1713440000000,
  "updatedAt": 1713440035000
}
```

A scoped export wraps this with metadata:

```json
{
  "version": 1,
  "scope": "day",
  "dateKey": "2026-04-18",
  "exportedAt": "2026-04-18T13:00:00.000Z",
  "day": { ... }
}
```

Week / month / year exports follow the same pattern with additional nested `days`, `weeks`, `months` maps.

Block categories are one of: `health`, `peace`, `work`, `growth`, `family`, `self`.

---

## Privacy

- **No network calls** except loading Google Fonts on first open (cached thereafter).
- **No telemetry**, no analytics, no beacons.
- **No accounts**, no sign-in, no cloud sync.
- **No sharing** — your data stays on the device until you explicitly export it.
- The optional folder sync writes only to the folder you select.

If you want total isolation, you can save the HTML and the fonts locally and run it fully offline.

---

## Troubleshooting

### My data disappeared
IndexedDB is scoped per-origin. Opening the HTML from a different path (e.g. `file:///Desktop/atlas.html` vs `file:///Downloads/atlas.html`) creates a fresh store. Keep the file in one stable location, or use a simple local server.

### Folder sync stopped working after I closed the browser
This is expected. Chrome / Edge require re-authorization each session. Go to Settings and click **Choose folder** again.

### Nothing happens when I click "Choose folder"
Your browser doesn't support the File System Access API. This is Chrome / Edge only. Use Export / import as a backup mechanism instead.

### Import says "Invalid JSON file"
Check that the file is a valid JSON export from Atlas. If you edited it manually, validate it with a JSON linter first.

### I want to migrate to a new computer
1. On the old machine: Settings → *Export full backup*
2. Copy the resulting `atlas-backup-all_...json` file
3. On the new machine: open the HTML, go to Settings → *Import JSON file*
4. In the review modal, click **Select all** → Import selected

### The app feels slow with a lot of data
IndexedDB scales well but the month view builds day-by-day. If you have several years of dense history, month navigation may take a moment. Everything else stays instant.

---

## Design philosophy

A few deliberate choices worth naming:

**No gamification, no streaks, no guilt.** Missing a day does nothing bad. No red warnings, no pressure. A routine should support you, not police you.

**Editorial, not dashboard.** Fraunces serif headers, warm paper background, sage accent. It's designed to feel like opening a thoughtful journal, not a productivity spreadsheet.

**Health first.** The default plan puts sleep, movement, and meditation at the start of the day and guards the evening for family and rest. Deep work on AI skills is important but sits *after* the non-negotiables.

**Customize everything, but gently.** You can change every block, every time, every category — but the defaults are opinionated starting points built from real research on senior SWE growth and well-being, not blank fields.

**Data ownership.** Your routine is personal. The app ensures you own it absolutely — via IndexedDB, via exports, via real JSON files on disk. You can always walk away with everything.

---

*"We are what we repeatedly do."*
