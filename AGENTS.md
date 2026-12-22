# Bulk Manager — handoff for coding agents

Repo `inathael-58/SillyTavern-Bulk-Manager` (public) · SillyTavern extension · version **2.2.3** · default branch `main` · handoff written 2026-12-09.

The README is the user guide (Thai). This file is for whoever changes the code.

## What it does

Select many characters, personas or lorebooks, then delete, duplicate or back them up at once. Deleting offers a .zip backup first. The Lorebook tab is the former Lore Tidy extension: shows where each lorebook is used and finds unused ones.

## Where its data lives

No own database; works on ST's files through its API.

## Talks to

Public API `BulkManager.open({ tab, select })` (used by Reverie). Tells `ChatAutoBackup` about unlinked chats so Dropbox gets the new header. Slash commands `/bulk`, `/loretidy`.

## Files

- `README.md` (154 lines) — User guide (Thai).
- `diagnostics.js` (161 lines) — Shared file (same in every repo). Copy whole; never edit here only.
- `index.js` (1250 lines) — Bulk Manager — SillyTavern UI extension Select many characters, personas or lorebooks at once, then delete, duplicate or back them up in one go. Deleting always offers a…
- `lib.js` (325 lines) — Bulk Manager — pure helpers (no SillyTavern imports, so they run under node --test).
- `lorebooks.js` (891 lines) — Bulk Manager — Lorebook tab (formerly the Lore Tidy extension) Shows where every lorebook is used (character primary / extra books, persona, Global, chat lore of every…
- `manifest.json` (12 lines) — ST extension manifest.
- `package.json` (6 lines)
- `style.css` (335 lines) — Bulk Manager — uses SillyTavern theme variables so it follows any theme
- `test/lib.test.mjs` (193 lines) — tests
- `theme-palette.js` (247 lines) — Shared file (same in every repo). Copy whole; never edit here only.

## Build, test, release

- Tests: `npm test` (runs `node --test test/*.test.mjs`). Run before every commit.
- Release: bump `manifest.json` version **and** `const VERSION` in `index.js` together.

## Watch out

- Imports ST internals directly (`script.js`, `personas.js`, `power-user.js`, `world-info.js`). These break first when ST updates.
- Big deletes are throttled (2.2.3) so they don't flood the server; keep it that way.
- Deleting is destructive: never remove the backup-before-delete default.

## Latest changes (newest first)

- 2026-11-21 Big deletes no longer flood the server or the browser (2.2.3)
- 2026-11-17 Inputs in the panels follow the palette, not ST's grey film
- 2026-11-17 Readable text on accent fills; space between button icons and labels (2.2.2)
- 2026-11-17 One visual system: icon badges, readable badge colors, locked radii (2.2.1)
- 2026-11-17 Tell Chat Auto Backup about unlinked chats so Dropbox gets the new header
- 2026-11-17 Unlink dead Chat Lore links without opening each chat (2.2.0)

---

## Rules shared by every inathael-58 SillyTavern extension

These repos were built as one family. The same rules hold in all of them.

### Who uses this and where
- Owner: Kitima (GitHub `inathael-58`), Thai. User-facing text (UI labels, toasts, README) is **Thai**; code comments and commit messages are **English**.
- Runs on **hosted SillyTavern** (a VPS the owner cannot configure: no server plugins, no config changes) and **TauriTavern** (native SillyTavern port) on iPhone and iPad. Phones are the main screen. Every iPhone browser is WebKit, so test assumptions against iOS Safari, not desktop Chrome.
- Installed through SillyTavern → Extensions → Install extension → repo URL. Anything that needs a server plugin is not an option.

### Workflow
- Work on a branch, open a PR, merge into the default branch. Past branches are named `claude/<name>`; use any name you like.
- Commit messages: one English line in the imperative, with the new version in parentheses when it is a release, e.g. `Keep the tray under Quick Dock's z-index (1.6.4)`.
- Change only what the task asks. Do not rewrite or reformat whole files; these files are tuned by hand and a rewrite loses fixes that are not obvious from the code.

### Versions (this has broken several times)
- A release bumps **both** `manifest.json` → `"version"` **and** `const VERSION` in the code (see the repo section for which file). The update toast compares the two; if they differ it loops forever ("tap to load the new version" never goes away).
- After editing `manifest.json`, check it still parses (`node -e "JSON.parse(require('fs').readFileSync('manifest.json'))"`). A commit once left it empty and the extension stopped loading.

### Shared files: copy whole, never edit in one repo only
These files are identical across repos. Never patch them locally. If one must change, bump its version constant and copy the same file to every repo that has it.
- `theme-palette.js` (`PALETTE_VERSION 4`): readable, opaque colors computed from the user's theme.
- `float-colors.js`: adaptive colors for floating buttons.
- `night-palette.js` (`NIGHT_VERSION 1`): dark-room night mode.
- `diagnostics.js`: on-screen Diagnose button (phones have no console).

### Code layout
- Pure logic lives in `lib.js` / `core.js` / `engine.js` with **no DOM and no SillyTavern imports**, so it runs under `node --test`. Keep it that way: put new logic there and test it.
- Run the tests before every commit when the repo has them (`npm test` or `node --test …`, see the repo section).
- Prefer `SillyTavern.getContext()` over importing ST's internal modules (`../../../script.js` etc.); internal imports break when ST updates.
- Each extension exposes itself on `globalThis.<Name>` and some talk to each other (see "Talks to"). Do not rename those globals, events or element ids.

### Phone UI rules (each one cost a release)
- **No `transform` on `position: fixed` elements.** ST puts a 3D perspective on `<html>`; WebKit then draws fixed layers wrongly. Place floating buttons in px from `visualViewport`.
- Size full-screen layers with `100vh` then `100dvh`, never `height: 100%` or `top:0; bottom:0` (can be 0px tall on iPhone).
- Open panels from `click`, not `pointerup`/`touchend` (the same tap otherwise closes it). Let the backdrop ignore clicks for ~450 ms after opening.
- Un-hide the panel first, then render, and catch render errors so they show on screen.
- Settings panel (Extensions tab): long dropdown options and unbroken Thai text widen the whole column on iPhone. Constrain width (`min-width: 0`, `max-width: 100%`, `overflow-wrap: anywhere`) and test at 375 px.
- Respect Reduced Motion, but keep busy spinners turning (slower).

### Look: one visual system
- Information panels are **opaque**; floating buttons may stay translucent.
- Contrast floor on panels: text 4.5:1; icons, accent borders, state colors 3:1. Take colors from the palette variables, never literal hex.
- One accent per extension. One grey family. At most four border radii, defined once as tokens on `:root`.
- Icons are Font Awesome classes (ST already loads them), not emoji. No decorative gradients, glow, sparkles or confetti on extension chrome.
- Old code breaks some of these; apply them to what you touch, don't mass-rewrite.

Full guides are in the `skills/` folder of the handoff pack: `sillytavern-extension-overlays`, `sillytavern-extension-settings-ui`, `sillytavern-theme-colors`. Read the matching one before UI work.

### Thai text
- When writing Thai text that a chat model will read (prompts, greetings), put no space before or after names or `{{user}}`; models copy the spacing.
- Thai has no word spaces. Word splitting uses `Intl.Segmenter('th')`. Keep this in mind for search, keyword matching and line wrapping.

## Efficient Execution & Token Budget
- **Targeted Reads:** Read only files directly relevant to the task. Avoid broad codebase scans when target files are known.
- **No Redundant Reads:** Do not reread an already-inspected file unless it was modified, new evidence requires it, or prior details were lost after context compaction.
- **No Loop Verification:** Reuse findings from previous reads and tool outputs. Do not repeatedly summarize, re-plan, or re-verify established facts.
- **Strict Subagent & Browser Policy:** Never spawn subagents, browser agents, or Playwright unless explicitly requested or strictly required for the task.
- **Scoped Testing:** Run only tests directly related to the changed files or functions (e.g., skip full test suites for CSS/UI tweaks).
- **Stop When Done:** Make focused edits, verify once, then stop immediately and report. If blocked, state the exact blocker instead of repeating the same checks.
