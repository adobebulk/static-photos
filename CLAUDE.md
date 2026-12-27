# CLAUDE.md — static-photos

Context file for both Cowork and Claude Code. Keep this up to date as the project evolves.

> **Architecture redesigned 2026-05-21, single-host decision 2026-05-22.** The project moved from a Mac-Mini-as-hub model to a **decoupled (Jamstack) architecture**: build the site from code, store the heavy assets in object storage, run the admin as serverless code. Everything is served from **one hostname** (`photos.ctsmith.org`) via a single Cloudflare Pages project. Migration is complete — this file is the authoritative working summary.

---

## What this is

A self-hosted photo gallery for an amateur photographer. A fast **static Hugo site** for visitors, plus a private **serverless admin** for managing photos from anywhere (phone or laptop). Everything runs on **Cloudflare + GitHub** (both already in use) — no new vendor, and no always-on server to babysit. The owner keeps RAW originals on a personal backup drive; only web-ready exports enter the pipeline.

**Repo:** https://github.com/adobebulk/static-photos

---

## Target architecture

```
You (phone / laptop, anywhere)
  → photos.ctsmith.org/admin     [Cloudflare Access login gate]
    → Pages Function (/api/*)    [admin backend — serverless, scales to zero]
        1. Resize via Cloudflare's image-transform binding (AVIF + JPEG, strip all metadata)
        2. PUT variants → ASSETS_BUCKET (public R2); original → ORIGINALS_BUCKET (private R2)
        3. Commit series metadata (TEXT ONLY) → GitHub
        4. Ping Cloudflare Pages deploy hook   ← the "Publish changes" button

GitHub repo (Hugo source + per-series manifest, NO binaries)
  → Cloudflare Pages build (fast — no image processing)
    → static HTML/CSS + Functions on Cloudflare's CDN

Visitor → photos.ctsmith.org          [Pages / CDN for HTML]
  → photos.ctsmith.org/assets/*       [Pages Function → R2 stream, edge-cached]

RAW originals → personal backup drive (never enter this pipeline)
```

**Single hostname.** Everything is `photos.ctsmith.org` — no `admin.` or `assets.` subdomains:

| Path | What serves it |
|---|---|
| `/` and all gallery pages | Hugo static output (Cloudflare Pages CDN) |
| `/admin` | Static admin UI HTML (served by Pages from `site/static/admin/`) |
| `/api/*` | Pages Function (`functions/api/[[route]].js`) — gated by Cloudflare Access |
| `/assets/*` | Pages Function (`functions/assets/[[path]].js`) — streams from R2, edge-cached |

Cloudflare Access is configured to gate `/admin*` and `/api*`; gallery pages and `/assets/*` are public.

The Mac Mini is **out of the serving/admin path entirely** — Caddy, `cloudflared`, launchd, and the `sauron` server account are all retired.

---

## Documentation hygiene — ENFORCED

Every commit that changes behaviour (feature, fix, refactor) **must** include all of the following in the same commit. No exceptions.

1. **Version bump** — increment `package.json` version and `wrangler.toml [vars] PACKAGE_VERSION` together (minor bump for features, patch for fixes).
2. **CLAUDE.md** — update Hugo template notes, data models, API table, known issues, current state, and version number in the Versioning section. If a TODO is done, remove it.
3. **README.md** — update the version line and any section that describes changed behaviour.
4. **Delete unused files** — remove any file that is no longer referenced.

This is not optional clean-up. A commit that skips any of these is incomplete. Claude Code sessions must treat docs and versioning as part of the same unit of work as the code change.

---

## Development pipeline — ENFORCED

Every code change — feature, fix, refactor — follows this pipeline without exception.

### 1. Branch
Create a branch before touching any code.
- Naming: `feat/<short-description>`, `fix/<short-description>`, `chore/<short-description>`
- Example: `git checkout -b fix/random-series-slugs`
- Never commit directly to `main`.

### 2. Work
Make commits on the branch. Commit messages: `type: short description`.
Apply all documentation hygiene rules (version bump, CLAUDE.md, README.md, delete unused files) in the same commit as the code change.

### 3. Self-review
Before declaring work done, re-read the diff (`git diff main..HEAD`). Check:
- No debug logging left in
- No dead code or unused imports
- Non-obvious logic has an inline comment explaining *why*, not just *what*
- All changed behaviour is reflected in CLAUDE.md and README.md

### 4. Leave the branch open
Do not merge to `main`. Push the branch and stop. The human reviews and merges (or asks Codex to review first).

### 5. Merge only after review
Merge to `main` only when explicitly instructed after review. Squash if the branch has noisy intermediate commits.

---

## Tech stack

| Layer | Tech | Notes |
|---|---|---|
| Static site | Hugo (extended) | `brew install hugo`. No longer processes images at build. |
| CSS | Tailwind CSS v3 | Built via CLI, not PostCSS |
| Lightbox | PhotoSwipe v5 | Loaded from jsDelivr CDN |
| Hosting | Cloudflare Pages | Builds Hugo on push + on deploy-hook. Free tier. |
| Asset serving | Pages Function `/assets/*` | Streams from R2; edge-cached immutably. |
| Asset storage | Cloudflare R2 | Two buckets: `ASSETS_BUCKET` (public variants + public originals) + `ORIGINALS_BUCKET` (all originals, private). No egress fees. |
| Image processing | Cloudflare Transform via Workers | `fetch(url, { cf: { image: {...} } })` — 600/1200/2400px AVIF + JPEG; strips all metadata. Source URL must use R2 custom domain (`r2.photos.ctsmith.org`) — cf.image is not applied on same-zone Worker→Worker subrequests. |
| Admin backend | Pages Functions (`/api/*`) | Serverless. Talks to R2 + GitHub. |
| Admin UI | Static HTML at `/admin` | One self-contained file, vanilla JS (see "Admin UI notes"). `site/static/admin/index.html` — served by Pages, gated by Access. |
| Auth | Cloudflare Access | Gates `/admin*` and `/api*` on `photos.ctsmith.org`. |
| Deploy trigger | Cloudflare Pages deploy hook | The admin "Publish changes" button calls `POST /api/rebuild`, which POSTs to `DEPLOY_HOOK_URL`. The admin then polls `GET /api/deploy-status` when `CF_ACCOUNT_ID` + `CF_API_TOKEN` (Pages Read) are set. |

---

## Directory structure

```
static-photos/
├── CLAUDE.md                   ← you are here (working summary)
├── RUNBOOK.md                  ← Cloudflare/GitHub account setup guide
├── README.md                   ← orientation for developers
├── .dev.vars.example           ← copy to .dev.vars for local wrangler dev
├── package.json                ← root: Tailwind + dev scripts
├── tailwind.config.js          ← scans site/themes/gallery/layouts/**
├── wrangler.toml               ← Pages project config + R2 bindings
├── functions/                  ← Cloudflare Pages Functions
│   ├── _lib/
│   │   ├── env.js              ← central binding/var registry (getEnv helper)
│   │   ├── github.js           ← GitHub Trees API — atomic multi-file commits
│   │   ├── manifest.js         ← front-matter parse/serialize, slugify, ID helpers
│   │   └── staging.js          ← _pending/ staging layer
│   ├── assets/[[path]].js      ← R2 stream handler (edge-cached)
│   └── api/[[route]].js        ← admin API router
├── admin/
│   └── public/
│       └── index.html          ← admin UI source (keep in sync with site/static/admin/)
├── scripts/
│   └── rebuild.sh              ← local Hugo preview shortcut
└── site/                       ← Hugo site root (run hugo --source site)
    ├── hugo.toml               ← assetsBaseURL = "/assets"; baseURL = production domain
    ├── data/settings.yaml      ← site title, navLabel, photographer, description
    ├── assets/css/input.css
    ├── static/
    │   ├── css/style.css
    │   └── admin/index.html    ← admin UI served at /admin (keep in sync with admin/public/)
    ├── content/projects/
    │   ├── _index.md
    │   └── <series-slug>/      ← branch bundle
    │       ├── _index.md       ← manifest: front matter + photos[] (NO image files)
    │       └── <id>.md         ← per-photo permalink stub (photoid only)
    └── themes/gallery/layouts/
        ├── index.html           ← homepage: series grid (manifest-driven)
        ├── 404.html
        ├── projects/
        │   ├── section.html    ← series page: photo grid + PhotoSwipe (R2 srcset)
        │   └── single.html     ← per-photo permalink + OG tags
        └── partials/{head.html, header.html, og.html, getphoto.html}
```

---

## Key commands

```bash
# Local dev: Tailwind watch + Hugo live server → http://localhost:1313
npm run dev

# Production build (CI / Cloudflare Pages runs this)
npm run build            # tailwind --minify && hugo --source site --minify

# Local Pages Functions dev (stubs return 501; /assets/* errors without R2 binding)
npx wrangler pages dev site/public

# Photo pipeline harness (mocked R2 + edge-cache stub) — must print ALL PASSED
npm run test:pipeline

# Live admin Worker logs (production)
npx wrangler tail
```

The full ship pipeline (branch → reproduce → fix → verify → version/docs → review → push → PR, plus pulling engine changes from Basalt) is the project skill `.claude/skills/basalt-workflow/SKILL.md`. Codex: read that file and follow it.

Publishing photos happens through the **admin UI** (at `photos.ctsmith.org/admin`, gated by Cloudflare Access), not the CLI.

---

## Versioning

Source of truth is `package.json`. When bumping the version, update `package.json` **and** `wrangler.toml [vars] PACKAGE_VERSION` together. `site/data/version.yaml` is generated at build time by `scripts/write-version.js` — do not commit it (it is gitignored). Current version: **1.7.1**

---

## Data models

### Series / photo manifest

Each series is a Hugo **branch bundle** (`_index.md`) carrying a **manifest** instead of image files (no binaries in git). Each photo additionally gets a tiny stub page `<id>.md` (just `photoid: "<id>"`) so it has its own permalink; all photo data is still read from the manifest (single source of truth):

```yaml
---
title: "Iceland 2025"
description: "Volcanic landscapes and midnight sun."
date: "2025-08-01"
draft: false
cover: "001"                 # photo id used for the homepage cover
downloadsDefault: false      # series-level default for public original downloads
lastPhotoId: 3               # high-water mark; photo ids are never reused (see v1.6.2)
photos:
  - id: "001"
    key: "iceland-2025/001"  # R2 key prefix for this photo's objects
    width: 6000              # original pixel dimensions (srcset / lightbox / OG)
    height: 4000
    caption: "Midnight sun over the glacier"
    body: |                  # optional long-form markdown; shown on per-photo permalink
      The light at 2am was unlike anything I'd seen.
    downloadable: true       # per-photo override of downloadsDefault
    rev: 1                   # set by "Remake this photo" (rebake); public variant URLs get ?v=<rev>
seriesPosts:               # optional list of posts attached to this series
  - slug: "my-trip-report"
    label: ""              # optional display override; falls back to post title
---
```

`cascade: { draft: true }` is added and removed by the API along with `draft: true`, so a hidden series hides its photo pages too (not the pool, see below).

Photo order = array order (reorder freely without renaming; permalinks key off the fixed `id`).

**R2 object layout, per photo** (`<series>/<id>/...`):

```
iceland-2025/001/original.jpg   # full-res (ORIGINALS_BUCKET by default; ASSETS_BUCKET if downloadable)
iceland-2025/001/2400.avif  2400.jpg   # desktop lightbox
iceland-2025/001/1200.avif  1200.jpg   # mid / mobile lightbox + OG preview (use .jpg)
iceland-2025/001/600.avif   600.jpg    # grid thumbnail
```

**On upload** the admin: resizes to 600/1200/2400px AVIF + JPEG via Transform via Workers (source = a one-off `_transform/<uuid>.jpg` object read through the R2 custom domain, deleted after the bake — the original is never put at its public download key unless the photo is downloadable); strips all metadata (privacy-first — protects GPS, also drops camera EXIF); PUTs variants to ASSETS_BUCKET and original to ORIGINALS_BUCKET; leaves the public original in ASSETS_BUCKET only when the series default allows downloads; stages the updated manifest to `_pending/` in ORIGINALS_BUCKET **after each photo** (a later failure in the same request cannot orphan already-baked objects). Failed bakes delete any objects written for that `slug/id` so a retry is clean. Changes reach GitHub only when "Publish changes" is pressed in the admin (`POST /api/rebuild` → `flushStaging` → one commit → deploy hook).

**Downloadable originals:** the original lives in ORIGINALS_BUCKET. Marking a photo `downloadable` copies it into ASSETS_BUCKET; un-marking deletes the public copy and purges the CDN cache. New photos inherit `downloadsDefault` unless explicitly overridden. No Worker sits in the download path — the original is a plain CDN object once public.

### Text posts

Pure markdown content pages — no photos required. Hugo leaf bundles under `site/content/posts/<slug>/index.md`. All staged to `_pending/` in ORIGINALS_BUCKET like series.

```yaml
---
title: "On Shooting in Flat Light"
date: "2026-05-23"
draft: false
featured: false
excerpt: ""
---
Full markdown body here...
```

Staging helpers in `functions/_lib/staging.js`: `getStagedPostSlugs`, `isStagedPostDeleted`.

### Photo pool (`POOL_SLUG = "_pool"`)

A permanent, never-published special series that acts as a staging area for bulk photo drops. Not listed on the public site (always `draft: true`) and excluded from the Series list in the admin. **Each published pool photo keeps its own page** (`/projects/_pool/<id>/`) for anyone given the link: the `[[cascade]]` in `site/hugo.toml` keeps those pages out of the sitemap, feeds and lists, and `head.html` adds a `noindex` robots tag. The ids are sequential, so a page can be guessed; don't treat the pool as private.

**Two storage phases:**

- **Raw** (instant on drop, no processing): `ORIGINALS_BUCKET: _pool/raw/<pid>/original.jpg` with `customMetadata { filename, width, height, uploadedAt, status: "raw" }`. `pid` is `crypto.randomUUID()`.
- **Processed** (after `POST /api/pool/process`): variants live in `ASSETS_BUCKET: _pool/<id>/600.avif` etc., original in `ORIGINALS_BUCKET: _pool/<id>/original.jpg`. `id` is sequential (001, 002, …) via `nextPhotoId()` and never reused (pool manifest carries `lastPhotoId`). Manifest entry in `site/content/projects/_pool/_index.md` staged to `_pending/` — becomes part of GitHub on next Rebuild.

**Move** preflights all variants/original, copies them to the target series key prefix, stages both manifests, then deletes pool objects. No re-processing. Manifests are staged per photo before source deletion so a mid-batch timeout cannot drop a photo from both series and pool.

**Background processing:** `POST /api/pool/process` is the single endpoint for both the admin's "Prepare photos" button and any external scheduler. It processes up to `limit` (default 6) raw photos per call and returns `{ processed, remaining }`. The pool manifest is staged after each successful bake, *then* the raw object is deleted. The admin loops until `remaining === 0`. For a cron-driven auto-processing Worker, see TODO in Known Issues below.

### Site settings (`site/data/settings.yaml`)

```yaml
title: "Photos"
navLabel: "Work"
photographer: "Your Name"
description: "A photo gallery"
heroPhotoKey: ""      # "<series-slug>/<photo-id>" — parsed at build time to derive caption + permalink
heroLink: ""          # unused (permalink is always derived from heroPhotoKey); kept for backwards compat
featured: []          # ordered list of { type: "series"|"post"|"photo", slug, label, photoId? }
```

---

## Admin API

| Method | Path | Description |
|---|---|---|
| GET | `/api/projects` | List all series (from manifests), each with `coverPhoto` and `preview` (first 6 photos) for thumbnails |
| POST | `/api/projects` | Create series `{ title, description }` |
| GET | `/api/projects/:slug/photos` | List photos in a series |
| POST | `/api/projects/:slug/photos` | Upload photos → resize → R2 → manifest |
| PATCH | `/api/projects/:slug/photos/:id` | Edit `{ caption, body, downloadable }`, reorder |
| DELETE | `/api/projects/:slug/photos/:id` | Delete a photo (all R2 objects + manifest entry) |
| POST | `/api/projects/:slug/photos/:id/rebake` | Regenerate variants from the private original (admin "Remake this photo"); never deletes the original |
| PATCH | `/api/projects/:slug` | Update metadata `{ title, description, cover, draft, downloadsDefault }` |
| POST | `/api/projects/:slug/publish` | Publish/unpublish `{ draft: bool }` |
| POST | `/api/rebuild` | Flush staged changes → GitHub commit + ping Pages deploy hook |
| GET | `/api/deploy-status` | Latest production Pages deploy `{ configured, live, ok, message, commit }` |
| GET | `/api/settings` | Read `site/data/settings.yaml` |
| PATCH | `/api/settings` | Update settings (merges; does not wipe missing keys) |
| GET | `/api/posts` | List all posts (GitHub + staging, exclude staged-deleted) |
| POST | `/api/posts` | Create post `{ title, body, excerpt, featured }` |
| GET | `/api/posts/:slug` | Get one post (front matter + body) |
| PATCH | `/api/posts/:slug` | Update `{ title, body, excerpt, featured, draft }` |
| DELETE | `/api/posts/:slug` | Delete post |
| POST | `/api/posts/:slug/publish` | Toggle draft `{ draft: bool }` |
| GET | `/api/version` | Returns `{ version }` from `PACKAGE_VERSION` env var |
| GET | `/api/staging` | Pending `_pending/` entries `{ files, deletions, changes: [{ path, action: "write"\|"delete" }] }`; the admin lists these as unpublished changes |
| POST | `/api/pool` | Drop raw photos instantly `multipart/form-data photos[]` → ORIGINALS_BUCKET `_pool/raw/<pid>/` — no resize |
| GET | `/api/pool` | List pool `{ raw: [...], processed: [...] }` — raw from R2 list, processed from pool manifest |
| POST | `/api/pool/process` | Process raw → variants via Transform via Workers → ASSETS_BUCKET `_pool/<id>/`; accepts `{ limit }` (default 6); returns `{ processed, remaining }` |
| DELETE | `/api/pool/raw/:pid` | Discard an unprocessed raw drop |
| DELETE | `/api/pool/:id` | Discard a processed pool photo (all R2 objects + manifest entry) |
| POST | `/api/projects/:slug/photos/from-pool` | Move processed pool photos into a series `{ ids: [...] }` — copy variants/original (no re-processing), update both manifests |

All routes implemented in `functions/api/[[route]].js`. Write routes stage to `_pending/` (ORIGINALS_BUCKET); `POST /api/rebuild` calls `flushStaging()` then pings the deploy hook. Pool manifest changes are staged on `process` and `from-pool` — they reach GitHub on the next Rebuild.

---

## Hugo template notes

- **No build-time image processing.** Templates read the `photos` manifest and emit `srcset` URLs at `{{ .Site.Params.assetsBaseURL }}/<key>/<size>.<fmt>` → `/assets/...` — they do not use `.Resources`, `.Fill`, or `.Resize`.
- **Build variant URLs with `partials/asset-url.html`** (`partial "asset-url.html" (dict "photo" $p "file" "600.jpg")`, optional `"key"`). It appends `?v=<rev>` after a rebake, because variants are rewritten in place and `/assets` is cached immutable. Pass an empty `dict` rather than nil when there may be no photo.
- **og:image / twitter:image** must be absolute. `og.html` uses `absURL` on the root-relative asset path to produce `https://photos.ctsmith.org/assets/<key>/1200.jpg`. (Always JPEG, never AVIF — unfurlers don't render AVIF.)
- **Homepage** (`index.html`): 4 sections — hero, featured row, series grid, recent posts strip.
  - Hero: left out when its series is hidden or the photo is gone. Otherwise full page width at 16:9, capped at `80vh` tall; the photo is center-cropped to fit. `heroPhotoKey` is split on `/` to get `<series-slug>/<photo-id>`; series page is looked up via `site.GetPage` to find the photo's caption; clicking the hero goes to `/projects/<slug>/<id>/` (always derived, never from `heroLink`); caption renders as a gradient overlay if present.
  - Featured row: supports `type: series`, `post`, or `photo`. Photo type looks up the photo in the series manifest and links to the photo permalink. Recent posts strip deduplicates against featured posts.
- **Series page** (`projects/section.html`): grid thumbnails (600) + PhotoSwipe full (2400). First 6 eager, rest lazy. Photos with a `body` show a `✦` badge; clicking opens the lightbox; "Full post →" link appears in the lightbox when the current photo has body text.
- **Per-photo permalink** (`projects/single.html`): `/projects/<slug>/<id>/` — "← Series Title" back link at top; photo is wrapped in a PhotoSwipe anchor (single-item gallery, same CDN and init pattern as series page); prev/next navigation between photos in the series; conditional download link; optional `body` rendered as markdown below.
- **Posts list** (`posts/list.html`): `/posts/` — published posts with title, date, excerpt.
- **Post page** (`posts/single.html`): full-width readable layout, `{{ .Content }}` rendered by Hugo.
- **Pool exclusion:** `_pool` is permanently `draft: true`, so the homepage and series lists skip it and it has no series page. Its photo pages (`/projects/_pool/<id>/`) are built so a link works, but `[[cascade]]` in `site/hugo.toml` keeps them out of the sitemap, RSS and page lists, and `head.html` adds a `noindex` robots tag. `GET /api/projects` also leaves `_pool` out of the admin's Series list.
- Run Hugo as `hugo --source site` from repo root.

---

## Admin UI notes

- `admin/public/index.html` is the source; `site/static/admin/index.html` is an identical copy. No build step, no dependencies beyond the Schibsted Grotesk web font.
- Screens (`screens` object, addressed by hash such as `#/series/<slug>/<photo id>`): Series, Pool, Posts, Pages, Homepage. In Basalt `site/data/basalt.yaml` decides which exist; this site has no such file, so it gets Series, Pool, Posts and Homepage. From 900px wide there are three panes (list, sheet of photos, details); below that, one screen at a time with bottom tabs.
- **Blue means "not public yet":** it marks anything visitors can't see yet, plus the main button and the control in use. The selected photo gets a plain dark outline, not blue. Photo captions turn blue for edits made since the page was loaded; the publish box always lists everything pending. Don't use it for decoration.
- Fields with `data-save` save themselves when left (`saveField`); checkboxes with `data-toggle` save on change and flip back if the save fails. Posts, pages and the splash editor have a Save button, and `state.dirty` guards against leaving with unsaved words.
- Writes go through `queue(key, job)`, one at a time per key. Anything that can touch `settings.yaml` (including deletes, which clean up references) uses the `settings` key because settings are read-modify-write.
- The API appends uploads to the end of a series; the admin then moves them to the top with `photoOrder` (`putFirst`).
- Requests overlap. Capture what a save is for before awaiting, check the screen is still the same before touching it, address list items by name and not position, and use `loadPhotos` (which waits behind pending writes).
- Escape everything interpolated into HTML with `esc()`.

---

## Logging

```bash
npx wrangler tail        # live Pages Function logs (production)
```

During local `wrangler pages dev`, logs print to the terminal.

---

## Security model

- **Cloudflare Access** gates `/admin*` and `/api*` natively on `photos.ctsmith.org`. `static-photos.pages.dev` and its branch previews (`*.static-photos.pages.dev`) serve the same admin and API, and the code has no login check of its own, so **they need the Access policy too**. Added 2026-12-27; keep it if the project is ever renamed or recreated.
- **ASSETS_BUCKET** (public) serves only finished web variants + originals explicitly marked downloadable. **ORIGINALS_BUCKET** (private, no public domain) holds all originals.
- **Scoped GitHub token** for the admin's metadata commits — limited to this repo.
- **All metadata stripped** from the published sizes (no GPS leaks). Exception: a photo marked downloadable publishes its untouched original, location included; the admin warns before doing it.
- RAW originals never enter the pipeline; they stay on the personal backup drive.

---

## Cowork vs Claude Code — who does what

| Task | Tool |
|---|---|
| New features, redesigns, architecture decisions | **Cowork** |
| Live dev loop: template edits, CSS tweaks, Functions debugging | **Claude Code** in terminal |
| Upload photos, manage series | **Admin UI** (`photos.ctsmith.org/admin`) |
| Git commits, running scripts, installing packages, `wrangler` deploys | **Claude Code** |
| Updating this CLAUDE.md | Whoever makes the change |

**Important:** Don't run Cowork and Claude Code git operations simultaneously — `.git/index.lock` conflict.

---

## Known issues / TODO

- [ ] Two `POST /api/pool/process` calls running at once can each bake the same raw drop (a duplicate pool photo, never a wrong one). Claim raw objects before baking if a scheduler ever runs alongside the admin.
- [ ] Manifest compare-and-swap relies on R2 conditional puts (`If-Match` / `If-None-Match: *`), verified in wrangler's local R2 only — confirm once against production R2.
- [ ] Pool: presigned direct-to-R2 upload (bypass Worker for drop path; needs `aws4fetch` + `R2_ACCESS_KEY_ID`/`R2_SECRET_ACCESS_KEY` secrets against the `*.r2.cloudflarestorage.com` S3 endpoint).
- [ ] Pool: companion cron Worker with a `scheduled()` handler that calls `POST /api/pool/process` on a timer for true drop-and-go (Pages Functions don't expose `scheduled`; a separate Worker with its own R2 bindings + a Cloudflare Access service token is the recommended path).

---

## Current state (last updated: 2026-12-27)

### v1.7.1 — CURRENT
- Pulled from Basalt v0.5.2 (admin only).
- The selected photo gets a plain, thin dark outline. The hand-drawn blue loop around it is gone.

### v1.7.0
- Pulled from Basalt v0.5.1 (`functions/`, admin, `head.html`; instance wrangler and content unchanged). There is no `/api/config` here, so the admin falls back to its photo-site defaults and logs one harmless 404.
- Redesigned admin. Photos sit uncropped on a sheet with their details beside them (full screen on a phone); drag to reorder; Return in a caption moves to the next photo; "Publish changes" replaces "Rebuild" and names what is unpublished; the Homepage screen replaces Settings.
- `GET /api/staging` also returns `changes`; `GET /api/projects` also returns `coverPhoto`, `preview` and `downloadsDefault`.
- New uploads and photos moved from the pool go to the top of a series instead of the end.
- Pool photo pages still open for anyone with the link, but are out of the sitemap and RSS and ask search engines not to list them. A hidden series now hides its photo pages.
- A hidden series' photo no longer shows as the homepage hero. Allowing downloads asks first, because the original keeps its location data and is public at once.
- Docs: corrected the security model (pages.dev needs its own login) and the README's `ASSETS_R2_PUBLIC_URL` row, which named the private originals bucket. RUNBOOK.md is marked as finished history.

### v1.6.4
- Pulled from Basalt v0.4.4 (homepage template only; instance wrangler and content unchanged).
- Fix: the homepage hero sat against the left edge with a blank strip on its right whenever the window was wide enough for the `80vh` height cap to apply. The cap was also shrinking the width through `aspect-ratio`; the hero section now sets `width:100%`, so it always spans the page and the photo is cropped evenly around its center.

### v1.6.3
- Pulled from Basalt v0.4.3 (admin only; instance wrangler and content unchanged).
- Fix: after a page load the Rebuild bar said "Site up to date" even with changes pending. `refreshStagingStatus()` read `deployWatch` before its `let` had run and threw; it is now declared with the other admin state, above startup.
- Series detail: "Add photos" and "Add from pool" now sit above the photo list instead of below it.

### v1.6.2
- Pulled from Basalt v0.4.2 (kernel `functions/` + admin only; instance wrangler and content unchanged).
- Fix: uploads could show the wrong (previously deleted/moved) photo. Cause: `nextPhotoId()` was max+1, so deleting or moving out the top photo freed its id, and the transform source `${ASSETS_R2_PUBLIC_URL}/<slug>/<id>/original.jpg` was edge-cached and never purged, so a reused id baked the old image.
- Manifests now carry `lastPhotoId` (series and pool); upload, pool process and from-pool persist it in the same manifest write, and photo delete, pool discard and pool move-out record it from the pre-removal list, so ids are never reused — including on legacy manifests that predate the field.
- `generateVariants()` transforms from a unique `_transform/<uuid>.jpg` source in ASSETS_BUCKET and deletes it afterwards, so a bake can never read a stale cached original and a private original is never exposed at `/assets/<slug>/<id>/original.jpg`. The source URL is never logged, `/assets` refuses `_transform/` keys, and the URL is purged from the CDN after the object is deleted. A Worker killed mid-transform can leave an unguessable `_transform/` object behind. Photo delete, pool discard and pool-move also purge the R2-domain original URL.
- New `POST /api/projects/:slug/photos/:id/rebake` + "↻ Re-process" button on photo cards to repair photos baked from a stale original. It re-reads the manifest after transforming and only patches that photo's width/height, so edits saved meanwhile survive. Each rebake bumps the photo's `rev`; templates and the admin append `?v=<rev>` to its variant URLs, so browsers holding the old immutable copy fetch the new one after the next Rebuild.
- Rebuild never deletes staging records. After the GitHub commit it marks each committed revision `published` with a conditional rewrite (`If-Match` on the snapshot etag); a record replaced in the meantime fails the condition and stays pending for the next Rebuild. All staging readers (`readStaged`, `pendingCounts`, staged-slug listings, `updateManifest`) treat published records as absent, so GitHub stays the source of truth after a Rebuild. Published records remain in `_pending/` (one per path ever staged) and are reused by the next write to that path.
- Every series/pool manifest write goes through `updateManifest()`: compare-and-swap on the staged copy (`If-Match` on its etag, `If-None-Match: *` when nothing is staged yet), retried on conflict. New photo ids are reserved in the manifest *before* any R2 object is written, so concurrent uploads, pool processing and moves can no longer share an id or drop each other's changes. A failed bake leaves a gap in the numbering.

### v1.6.1
- Local admin can read public GitHub files and list series/posts without a real PAT (raw file reads; directory lists via unauthenticated Contents). Saving still needs `GITHUB_TOKEN`.
- Local Hugo 0.109: `hugo --source site` needs `--config hugo.toml`.

### v1.6.0
- CDN purge URLs use `PUBLIC_ORIGIN` (`https://photos.ctsmith.org`) instead of a hardcoded host.
- `DEPLOY_HOOK_URL` is a Pages secret only — do not put it in `wrangler.toml [vars]` (wrangler-owned vars grey out in the dashboard).
- Admin Rebuild bar polls `GET /api/deploy-status` (Cloudflare Pages API) when `CF_ACCOUNT_ID` + `CF_API_TOKEN` (Pages Read) are set. Polling stops after three minutes even if Cloudflare still reports an active build.
- GitHub Contents reads for series/posts/settings no longer 500 the admin on 401 or a missing token (writes and uniqueness checks still throw).
- Settings writes require a readable GitHub baseline unless settings are already staged, so a token/API failure cannot overwrite live settings with defaults.

### v1.5.7
- Fix: nested admin sheets (Add from pool, Insert photo) now stack above the sheet that opened them. Escape closes only the top sheet.
- Fix: post photo picker includes Pool as a source, so a new post can insert a processed pool photo.
- Admin mobile: sticky Series/Posts/Pool chrome, Rebuild in the bottom bar, series table drops slug/Open columns, 640px breakpoint. Desktop layout unchanged.

### v1.5.6
- Fix: upload, pool process, and pool-to-series move now persist manifests after each photo before deleting source objects, so a Worker timeout cannot drop a photo from both R2 listing and staging.
- Fix: failed image bakes clean up any objects written for that `slug/id` (no leftover public original).
- Fix: admin rebuild bar reads `GET /api/staging` on load and after mutations, so a refresh no longer claims “Site up to date” while `_pending/` is non-empty.
- Fix: CDN cache purge retries once and logs failures instead of ignoring them.

### v1.5.5
- Fix: random new-series slug allocation now checks staging and GitHub before accepting a slug, avoiding silent manifest overwrite if a rare collision occurs.

### v1.5.4
- Fix: new series slugs are now random 6-character strings (e.g. k4m9zr), permanent and independent of the title. Existing series are unaffected.

### v1.5.3
- Fix: CDN cache purge now covers all variant and original asset URLs on photo/series/pool delete, not just the original.
- Fix: deleting a photo, series, or post now removes stale hero and featured[] references from settings.
- Fix: uploads and pool moves inherit `downloadsDefault` from the series instead of forcing `downloadable: false`.
- Fix: pool photo count (`remaining`) now uses actual `processedCount` instead of `toProcess.length`.
- Fix: pool-to-series move preflights all source objects before copying; copies all before deleting pool objects.
- Fix: R2 `list()` calls in staging and pool are now fully paginated (was truncating at 1000 objects).
- Fix: per-photo PhotoSwipe permalink pages bind the single-image gallery correctly; admin post delete handlers tolerate apostrophes in titles.
- Fix: homepage featured photo lookup uses `range`/`if` instead of `where` for reliable nested-key matching.
- Fix: Cloudflare cache purge batches up to 30 URLs per API call.

### v1.5.1
- Fix: Rebuild no longer fails with `422 GitRPC::BadObjectState` when staged deletions reference paths that never reached GitHub. `flushStaging()` now checks each pending deletion against the GitHub Contents API and silently skips phantom deletes (pool stubs born and removed entirely within staging). All staging is cleared regardless, so no phantom deletes linger.

### v1.5.0
- Feature: **Photo Pool** — a permanent draft series (`_pool`) used as a staging area for bulk photo drops
  - Admin **Pool tab**: drop zone (raw instant upload via `POST /api/pool`), "Process pool →" button (calls `POST /api/pool/process` looping until `remaining === 0`), grid showing raw tiles (filename, dimensions, Discard) and processed tiles (thumbnail, select checkbox, Discard)
  - Move action bar: select processed pool photos → choose target series → Move; batched in groups of 5 to stay within subrequest budget
  - **"Add from pool →"** button in series detail panel opens a multi-select picker of processed pool photos; moves selected photos into the current series (no re-processing — variants are copied via R2 get+put+delete)
  - Pool excluded from Series list (server-side filter) and from public site (`draft: true` + existing Hugo draft filter)
  - Six new API routes: `POST/GET /api/pool`, `POST /api/pool/process`, `DELETE /api/pool/raw/:pid`, `DELETE /api/pool/:id`, `POST /api/projects/:slug/photos/from-pool`

### v1.4.1
- Fix: `getFile()` in `github.js` now decodes GitHub's base64 content through `TextDecoder`, preventing UTF-8 multi-byte characters (curly quotes, em dashes, etc.) from being corrupted to Latin-1 garbage on re-edit after rebuild

### v1.4.0
- Feature: series manifests now support `seriesPosts: [{slug, label}]` — posts attached to a series are shown as a "Related writing" section below the photo grid on the series page (draft posts and missing slugs are silently skipped)
- Admin: "Related writing" section in series detail panel — attach/detach published posts; attach dropdown excludes already-attached posts; `GET /api/projects` now returns `seriesPosts` per series; `PATCH /api/projects/:slug` now accepts `seriesPosts`

### v1.3.3
- Fix: "Featured" badge on post cards now reads from `settings.featured[]` (the source of truth) instead of post front matter — deselecting a post in Settings now immediately clears the badge

### v1.3.2
- Fix: photo picker ESC key now closes the overlay (was missing from the Escape handler); picker now uses `openSheet()` so body scroll is locked while picker is open

### v1.3.1
- Fix: photo picker "Insert photo →" button is now an explicit green verb button; clicking a thumbnail selects it (green border highlight) but does not insert — the button must be clicked to confirm

### v1.3.0
- Admin: "Feature on homepage" checkbox in post editor now syncs to `settings.featured[]` (the real source of truth for the homepage); `openEditPost` reads featured state from settings, not post front matter
- Admin: photo embed in post body — "⊕ Insert photo" button opens a series/photo picker that inserts markdown image syntax at cursor position
- Admin: mobile topbar now stacks (brand row above buttons row) on ≤480px; SLUG column hidden in series table on mobile

### v1.2.3
- Hero image: caption overlay from photo manifest; click always goes to photo permalink (derived from `heroPhotoKey`, not `heroLink`)
- Photo permalink page: "← Series Title" back link; clicking the photo opens PhotoSwipe (single-item gallery, same pattern as series page); prev/next navigation
- Admin: feature button on every photo card shows live state ("Featured ✓" badge + "Remove" when featured, "✦ Feature" when not); in-place UI update on toggle without panel reload; `panelSettings` cached per panel open; caption helper text below caption input
- Fix: `serializeFrontMatter` now emits a blank line between closing `---` and body, so Hugo renders post body as markdown (was missing the blank line separator)
- Fix: install `@tailwindcss/typography` plugin and wire into `tailwind.config.js` so `prose` classes (headings, lists, code blocks, etc.) actually render in post and photo body text
- Fix: "Full post →" in PhotoSwipe lightbox is now a styled pill button (frosted glass, border, bold text) centered above the UI bar rather than a plain underlined link that could be missed

### v1.1.0
- Lightbox "Full post →" link in PhotoSwipe when current photo has body text (`data-has-body` attribute + `uiRegister` hook)
- Hero configuration moved from Settings overlay to series detail panel; hero dropdown + Set/Clear buttons
- Featured `photo` type (single photo card on homepage) with `photoId`; "✦ Feature" shortcut on photo cards
- Date format standardised to `YYYY-MM-DD` across all templates
- Mobile CSS: `@media (max-width: 480px)` with 44 px touch targets, stacked layouts, iOS zoom prevention

### v1.0.0
- Hugo manifest-driven templates, per-photo permalinks, no build-time image processing
- Pages Functions: full admin API, R2 asset streaming, staging layer (`_pending/`), Transform via Workers via R2 custom domain
- Semantic versioning (package.json → wrangler.toml → site/data/version.yaml); footer version display
- Photo body text; text posts content type; homepage hero + featured row + recent posts strip
- Admin: batch upload, client-side pre-compression, full CRUD, posts tab, settings panel, photo reorder

### Retired
Mac-Mini hosting stack (Caddy, cloudflared tunnel, launchd, sauron account), Express admin server (`admin/server.js`), `DEPLOYMENT-PLAN.md`, Mac setup scripts — all deleted. Detail preserved in git history.
