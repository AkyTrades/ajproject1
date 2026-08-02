# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this project is

**TradersZone** — a static marketing/directory site for a trading-education
marketplace. Independent traders get a profile page with free preview clips,
paid courses, and a Discord community; visitors browse and filter them.

There is **no backend, no build step, no package manager, no test suite, and no
CI**. Everything is hand-written HTML, CSS, and vanilla ES6 loaded via plain
`<script src>` tags. Nothing here is transpiled or bundled — what is in the repo
is exactly what the browser runs.

## File map

| File | Role |
| --- | --- |
| `index.html` | Homepage: hero + stats, "how it works", trader directory (filters + grid), "why", apply CTA, FAQ, footer |
| `trader.html` | Profile shell. Empty `<main id="traderPage">` filled entirely by `script.js` from `?id=` |
| `apply.html` | Trader application form. **Self-contained** — its own inline `<script>`, does not load `script.js` or `data.js` |
| `admin.html` | Private review queue for applications. **Self-contained** inline `<script>`; loads `data.js` only for the live-trader count |
| `data.js` | The content database: `const TRADERS = [...]`. Single source of truth for everything the public site shows |
| `script.js` | Shared behavior for `index.html` + `trader.html` (nav, dropdown, grid render, profile render) |
| `styles.css` | All styling for every page, one dark theme, CSS custom properties in `:root` |
| `README.md` | Placeholder, effectively empty |

## Architecture and conventions

### Data flows one way: `data.js` → `script.js` → DOM

`data.js` defines a global `TRADERS` array. `script.js` reads it and renders.
**Adding a trader means adding one object to `TRADERS` — nothing else.** The
homepage grid, hero stat counters, market filters, and profile pages all derive
from it automatically.

Trader object shape (all fields are used by the renderer; keep them all):

```js
{
  id: "max-carter",              // URL slug → trader.html?id=max-carter; must be unique
  name: "Max Carter",
  handle: "@MaxFX",
  market: "Forex",               // must match a filter chip in index.html exactly (case-sensitive)
  style: "Day trading · Price action",
  years: 7,
  members: 1250,                 // rendered with .toLocaleString()
  rating: 4.8,                   // rendered with .toFixed(1)
  gradient: ["#22c55e", "#0ea5e9"],  // two hex stops; drives the avatar + clip thumbnails
  tagline: "…",                  // one line, card-length
  bio: "…",                      // paragraph, profile page only
  clips:   [{ title, length }],  // length is a display string like "4:12"
  courses: [{ name, desc, price }],
  discord: { name, price, perks: [] } | null,
}
```

Gotchas the renderer imposes:

- `market` is compared with `===` against the chip's `data-market`. A new market
  value needs a matching `<button class="chip" data-market="…">` in
  `index.html`, or its traders become unreachable via the filters.
- `priceRange()` in `script.js:43` calls `Math.min` over course prices plus the
  Discord price. A trader with **no courses and no discord** yields
  `From $Infinity`. Give every trader at least one priced offering.
- `initials()` takes `name[0]` of each space-separated word — it will throw on a
  double space.
- Unknown or missing `?id=` silently falls back to `TRADERS[0]`
  (`script.js:105`), it does not 404.

### Rendering style

Everything is built as template-literal HTML strings assigned to `innerHTML`.
There is no framework and no client-side router. Match that style rather than
introducing DOM-building helpers or a library.

`script.js` is shared by two pages and guards each block on the presence of its
anchor element:

```js
const traderGrid = document.getElementById("traderGrid");
if (traderGrid) { /* homepage-only code */ }
```

Keep that pattern — add new page-specific code inside a new `if (anchor)` block
so the same file stays safe to load everywhere.

### Escaping rules differ by page, on purpose

- `script.js` interpolates `TRADERS` content **unescaped**. That data is authored
  by the maintainer in-repo, so it is trusted. Do not paste untrusted text into
  `data.js`.
- `admin.html` handles applicant-submitted JSON and **must** escape: use the
  existing `esc()` helper (`admin.html:59`) for every interpolated value. Any new
  field rendered in the review queue needs `esc()` too.

### CSS

Single stylesheet, no preprocessor. Conventions:

- Theme values come from `:root` custom properties (`--bg`, `--surface`,
  `--border`, `--text`, `--text-dim`, `--accent`, `--gold`, `--radius`,
  `--font`). Use them instead of hard-coded colors.
- Sections are delimited by `/* ===== Name ===== */` banner comments. Add new
  rules under the matching banner, or create a new banner in the same style.
- One breakpoint only: `@media (max-width: 900px)` at the bottom of the file.
  Put responsive overrides there, not scattered inline.
- Component classes are shared across pages (`.btn`, `.btn-primary`,
  `.btn-ghost`, `.btn-outline`, `.btn-danger`, `.btn-sm`, `.btn-lg`, `.card`,
  `.container`, `.section`, `.tag`, `.stat`, `.form-card`, `.field`). Reuse
  before inventing.
- `.chat-*` (support chat widget) and `.testimonial*` rules exist in
  `styles.css` with **no HTML using them** — leftovers from removed features.
  They are safe to ignore; don't assume a chat widget exists.

## Common tasks

**Add or edit a trader** — edit `data.js` only. Give a unique `id`, a `gradient`
pair not already in use, and a `market` that matches an existing filter chip.

**Change site copy** — the marketing sections are hand-written HTML in
`index.html`; profile-page copy (section kickers, headings) is inside the
template literal in `script.js`.

**Add a page** — copy the `<header class="nav">` and `<footer class="footer">`
blocks from an existing page (there are no partials/includes; the nav and footer
are genuinely duplicated in every file, so a nav change means editing
`index.html`, `trader.html`, `apply.html`, and `admin.html`).

## The application pipeline

The apply → review → publish flow is deliberately manual and email-based:

1. A trader fills in `apply.html`. On submit, the form serializes to JSON and
   either POSTs to `FORM_ENDPOINT` (`apply.html:147`, empty by default) or falls
   back to a `mailto:` link addressed to `APPLICATIONS_EMAIL`
   (`akytrades@gmail.com`). The JSON is also shown on-page to copy manually.
2. The maintainer opens `admin.html` and pastes the application (raw JSON or the
   whole email — the first `{…}` block is extracted) into the review queue.
3. Applications are stored in **`localStorage` under `tz_applications`** — per
   browser, per machine. There is no server, so the queue does not sync, is lost
   when site data is cleared, and is not shared between devices.
4. Approving reveals a generated `data.js` entry (`generateEntry()`,
   `admin.html:76`) to copy-paste into `data.js` and commit.

Known rough edges in the generator, left as manual review steps:

- Always emits the same placeholder `gradient` — pick a unique pair by hand.
- Emits `rating: 0` and `members: 0`, which render as `★ 0.0` — set real values
  before publishing.
- Emits clips as `{ title: "Preview clip N", length: "0:00", url }`. The `url`
  field is **not read by `script.js`** — clip play buttons are placeholders that
  `alert()`. Retitle clips and set real lengths by hand.
- `parseCourseLine()` expects `Name — $149 — Description` and is tolerant but
  imprecise; check the parsed result.

`admin.html` is `noindex, nofollow` but has **no authentication** — it is only
private by obscurity. Don't add secrets to it.

## Unimplemented on purpose

These are placeholders; don't treat them as bugs unless asked to build them out:

- Checkout / payments — "Get access" and "Join community" buttons `alert()`
  (`script.js:213`).
- Video playback — clip play buttons `alert()` (`script.js:205`).
- Real form submission — `FORM_ENDPOINT` is `""`, so `mailto:` is the live path.

## Running and verifying

Open the HTML files directly (`file://`) — there are no `fetch` calls to the
site's own files, so everything works without a server. For a closer-to-prod
check, serve the directory:

```bash
python3 -m http.server 8000   # then http://localhost:8000/index.html
```

There are no tests, no linter, and no build. Verify changes by loading the pages
and checking the browser console:

- `index.html` — stat counters populate, all traders render, each filter chip
  narrows the grid, card links resolve.
- `trader.html?id=<id>` — profile renders for a valid id, and falls back to the
  first trader for a bad one.
- `apply.html` — submit shows the JSON panel and a working mailto link.
- `admin.html` — paste JSON, approve, confirm the generated entry is valid JS.
- Check the 900px breakpoint (mobile nav toggle + quick-menu dropdown).

## Git workflow

- Default branch is `main`; the remote is `AkyTrades/ajproject1`.
- Existing history is GitHub web-UI uploads ("Add files via upload"). Write real
  descriptive commit messages instead of copying that style.
- Work on a feature branch and push with `git push -u origin <branch>`. Do not
  push directly to `main` or open a PR unless explicitly asked.

## Tone and content notes

This site sells trading education, a regulated-adjacent, scam-heavy space. The
copy is deliberately careful and that carefulness is a feature:

- The risk disclaimer in the footer of `index.html` and `trader.html` is
  load-bearing. Keep it on any new public page.
- Never write copy that guarantees or implies guaranteed profits — the FAQ
  explicitly states traders who do so are removed.
- Keep the "education, not financial advice" framing intact.
