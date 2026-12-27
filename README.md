# static-photos

A self-hosted photo gallery for an amateur photographer. A fast static Hugo site for visitors, with a private serverless admin panel for managing photos from a phone or laptop — no always-on server.

Everything runs on **Cloudflare + GitHub**. Photos live in R2 (never git). Metadata commits are text-only. Current version: **1.7.0**

Content types: **photo series** (grid + lightbox + per-photo permalinks with optional long-form body text) and **text posts** (pure markdown, no photos required). The homepage supports an optional hero image (with caption overlay, linking to the photo's permalink), a curated featured row (series, posts, or individual photos), the full series grid, and a recent posts strip.

---

## Architecture

```
You (phone / laptop)
  → photos.ctsmith.org/admin       Cloudflare Access login gate
    → Pages Function (/api/*)      admin backend — serverless
        1. resize via Transform via Workers (AVIF + JPEG, strip EXIF)
        2. PUT variants → ASSETS_BUCKET (public R2)
        3. PUT original → ORIGINALS_BUCKET (private R2)
        4. stage metadata to _pending/ in R2

Admin "Publish changes" button
  → flushes staged changes → one GitHub commit → Pages build

GitHub (Hugo source + manifests, NO binaries)
  → Cloudflare Pages build (fast — no image work)
    → static HTML/CSS + Functions on CF CDN

Visitor → photos.ctsmith.org       Pages CDN for HTML
  → photos.ctsmith.org/assets/*    Pages Function → R2 stream, edge-cached
```

| Path | Served by |
|---|---|
| `/` and gallery pages | Hugo static output (Cloudflare Pages CDN) |
| `/admin` | Static HTML in `site/static/admin/` (Access-gated) |
| `/api/*` | Pages Function `functions/api/[[route]].js` (Access-gated) |
| `/assets/*` | Pages Function `functions/assets/[[path]].js` → R2 |

---

## Stack

| Layer | Tech |
|---|---|
| Static site | [Hugo](https://gohugo.io) (extended) — manifest-driven, no build-time image processing |
| CSS | Tailwind CSS v3 |
| Lightbox | PhotoSwipe v5 (jsDelivr CDN) |
| Hosting | Cloudflare Pages |
| Asset storage | Cloudflare R2 — two buckets: `ASSETS_BUCKET` (public variants + downloadable originals) and `ORIGINALS_BUCKET` (private originals + staging area) |
| Image resizing | Cloudflare Transform via Workers — 600/1200/2400 px AVIF + JPEG, EXIF stripped |
| Admin backend | Pages Functions (`/api/*`) |
| Auth | Cloudflare Access (gates `/admin*` and `/api*` on photos.ctsmith.org, static-photos.pages.dev and its previews) |
| Deploy trigger | Cloudflare Pages deploy hook (admin "Publish changes" button) |

---

## Local dev

### Prerequisites

```bash
brew install hugo node
```

### Install dependencies

```bash
npm install
```

### Run the site (Hugo + Tailwind watch)

```bash
npm run dev
# → http://localhost:1313
```

### Run with Pages Functions (needs R2 bindings)

```bash
cp .dev.vars.example .dev.vars   # fill in real values
npx wrangler pages dev site/public
```

A real `GITHUB_TOKEN` is required to save from admin. Public-repo reads (file contents and directory lists) work without one.

The `/api/*` and `/assets/*` routes require real R2 bindings from `.dev.vars`. The Hugo site itself works with just `npm run dev`.

---

## Repo structure

```
static-photos/
├── functions/
│   ├── _lib/
│   │   ├── env.js          central binding/var registry (getEnv helper)
│   │   ├── github.js       GitHub Trees API — atomic multi-file commits
│   │   ├── manifest.js     front-matter parse/serialize, slugify, ID helpers
│   │   └── staging.js      _pending/ layer — holds changes until published
│   ├── assets/[[path]].js  streams R2 objects, edge-cached immutably
│   └── api/[[route]].js    admin API router
├── admin/
│   └── public/index.html   admin UI source (keep in sync with site/static/admin/)
├── scripts/
│   └── rebuild.sh          local Hugo preview shortcut
├── site/
│   ├── hugo.toml
│   ├── data/settings.yaml  title, navLabel, photographer, description
│   ├── static/admin/       admin UI served at /admin by Pages
│   ├── content/projects/   series branch bundles (_index.md manifests, NO images)
│   └── themes/gallery/layouts/
├── wrangler.toml
├── package.json
└── tailwind.config.js
```

No image files ever enter `content/` or git. All photos live in R2.

---

## How publishing works

1. **Upload photos** via the admin panel — photos are resized and stored in R2; metadata is staged in `_pending/` (ORIGINALS_BUCKET).
2. **Edit metadata** (captions, cover, series settings) — all changes are staged.
3. **Publish** — the "Publish changes" button flushes all staged changes into a single GitHub commit, then POSTs to the deploy hook. Cloudflare Pages rebuilds the site (~30 seconds). When `CF_ACCOUNT_ID` and `CF_API_TOKEN` (Pages Read) are set, the admin polls `GET /api/deploy-status` until the production deploy finishes or three minutes elapse.

Staged changes are visible in the admin immediately (the API reads staging before falling back to GitHub). The admin reads what is pending from `GET /api/staging`, lists it as unpublished changes and marks edited photos in blue. Visitors see the updated site after the Pages build completes (~30 s). Destructive photo and series actions also purge affected `/assets/*` URLs so immutable CDN cache entries do not outlive deleted R2 objects. Upload, pool process, and pool-to-series moves persist the relevant manifest after each photo before deleting source objects, so a Worker timeout cannot drop a photo from both places. Photo ids are never reused (each manifest keeps a `lastPhotoId` high-water mark), and every bake transforms from a fresh, unguessable temporary object, so a new upload can never pick up a previously cached image and private originals are never exposed. If a photo ever shows the wrong image, **Remake this photo** in its details rebuilds the variants from the stored original. Remaking a photo bumps the photo's revision, so its public URLs change and visitors' browsers fetch the new image after the next publish. Manifest writes use compare-and-swap, so two admin tabs or a scheduler working at once cannot hand out the same photo id or drop each other's edits.

Photos in the **pool** aren't listed on the site, in its feeds or in search engines. Once published, a pool photo's own page still opens for anyone with the link, and the links are numbered, so don't use the pool for private photos.

Settings reads can still degrade gracefully when GitHub is unavailable, but settings writes require a readable GitHub baseline unless a staged settings file already exists. This prevents a temporary token or API failure from replacing live settings with defaults. Deploy-status polling stops after three minutes even when Cloudflare continues to report an active build.

---

## Required Cloudflare bindings

| Binding | Type | Purpose |
|---|---|---|
| `ASSETS_BUCKET` | R2 | Public bucket — web variants + downloadable originals |
| `ORIGINALS_BUCKET` | R2 | Private bucket — all originals + staging (`_pending/`) |
| `GITHUB_TOKEN` | Secret | Fine-grained PAT, Contents read/write on this repo |
| `GITHUB_REPO` | Var | `"owner/repo"` |
| `DEPLOY_HOOK_URL` | Secret | Cloudflare Pages deploy hook URL (never a wrangler.toml `[vars]` entry) |
| `ASSETS_R2_PUBLIC_URL` | Var | Public custom domain for **ASSETS_BUCKET**, e.g. `https://r2.photos.ctsmith.org` — used as Transform via Workers source. Never give ORIGINALS_BUCKET a public domain |
| `PUBLIC_ORIGIN` | Var | Public site origin, `https://photos.ctsmith.org` — used for CDN purge URLs |
| `CF_ZONE_ID` | Var | (optional) Zone ID for global CDN cache purge |
| `CF_ACCOUNT_ID` | Var | (optional) Account ID — admin polls Pages deploy status after publishing |
| `CF_API_TOKEN` | Secret | (optional) Cache Purge and/or **Cloudflare Pages Read** |
| `CF_PAGES_PROJECT` | Var | (optional) Pages project name; defaults to `static-photos` |

See **RUNBOOK.md** for full account setup instructions.

---

## Customising

- **Site title, nav label, photographer name, description** — the admin's Homepage screen (or edit `site/data/settings.yaml` directly)
- **Colors / typography** — `site/assets/css/input.css` and `tailwind.config.js`
- **Templates** — `site/themes/gallery/layouts/`
- **Admin on a phone** — one screen at a time with Series, Pool, Posts and Homepage tabs; tap a photo to edit it full screen, and use Reorder to drag photos.

---

## Workflow

| Task | Tool |
|---|---|
| New features, redesigns, architecture decisions | Cowork |
| Live dev loop — templates, CSS, Functions | Claude Code in terminal |
| Upload photos, manage series, publish | Admin panel at `/admin` |
| Git commits, scripts, wrangler deploys | Claude Code |

Do not run Cowork and Claude Code git operations simultaneously (`.git/index.lock` conflict).
