# PYKK

Simple, fast static websites for small local businesses — plus a self-hosted Next.js admin panel, client portal, appointment booking system, billing loop, and optional AI site factory.

Each client site lives as plain HTML, CSS and minimal vanilla JS under `sites/{slug}/` and runs on its own subdomain (`https://{slug}.example.com`). The management app in `web/` handles businesses, monthly billing (called a **bond** throughout this repo), client self-service, bookings, and automated site builds.

---

## What is included

- **Static client sites & starter templates** (`sites/_templates/`): four mobile-first, accessible starter templates (`barber`, `beauty`, `cafe`, `services`) with zero frameworks, CDNs or external webfonts, plus CLI scripts to scaffold, check and publish them.
- **Marketing homepage** (`index.html`): standalone landing page deployed straight from the repo root.
- **Admin panel** (`web/`, Next.js 15 App Router + TypeScript + Tailwind v4 + Drizzle ORM + MariaDB/MySQL):
  - Today dashboard (`/`) with pending links, waiting bills, overdues, recent payments with 10-minute undo, and today's bookings.
  - Businesses (`/businesses`, `/businesses/new`, `/businesses/[id]`) with automatic monthly billing on the Europe/London calendar, 6-character payment references, and grace-period auto-suspend/restore.
  - Public token-protected client payment pages (`/pay/[reference]?t=...`).
  - Payments ledger with filters & CSV export (`/payments`), financial stats & monthly costs (`/stats`), and settings + activity log (`/more`).
- **Client area** (`{slug}.{domain}/admin` backed by `/client-panel.js` and bearer-token `/api/client/*` endpoints): lets clients view their bond bills, edit hours/services/reviews to regenerate their site, and manage bookings.
- **Appointments** (`/booking.js` + `POST /api/booking`): Europe/London wall-clock availability checking against opening hours, past-slot blocking, double-booking protection, and IP rate limiting.
- **Site factory** (`/businesses/[id]/website`): intake form + WebP photo uploads (`sharp`) → optional OpenRouter AI generation with self-hosted font pairings, Playwright screenshot critique (`eyes.ts`), multi-model review (`council.ts`), strict validator, and a deterministic fallback renderer that always ships a working site.
- **Shared-hosting deployment** (`.github/workflows/deploy.yml` + `scripts/update.sh`): builds a standalone release via GitHub Actions onto a `deploy` branch so low-memory cPanel servers only pull and restart.

---

## Repository layout

```text
.
├── index.html                  # Standalone homepage (pykk.uk)
├── package.json                # Local-only tooling (html-validate, Playwright, axe, sharp)
├── docker-compose.yml          # Local MariaDB 10.11 dev database
├── scripts/
│   ├── new-site.mjs            # Scaffold or publish a static client site
│   ├── check-site.mjs          # HTML, link, image-weight, overflow & axe checks
│   └── update.sh               # Server update routine (pull, homepage sync, migrate, restart, uapi subdomains)
├── sites/
│   ├── _templates/             # Starter templates: barber, beauty, cafe, services
│   └── {slug}/                 # One static folder per client website
├── web/                        # Next.js 15 admin panel, API, pay pages & site factory
│   ├── .env.example            # Environment variable template
│   ├── drizzle/                # SQL migrations
│   ├── e2e/                    # Playwright end-to-end test (pay-page flow)
│   ├── font-assets/            # Self-hosted OFL fonts copied into generated sites
│   ├── public/                 # Shared client scripts (booking.js, client-panel.js/css)
│   └── src/                    # App routes, DB schema, auth, billing, site-factory
├── docs/                       # Detailed guides (deploy, client workflow, briefs)
└── .github/workflows/deploy.yml
```

---

## Prerequisites

- **Node.js** `>= 22`
- **pnpm** `10.26.1` (or enable Corepack: `corepack enable`)
- **Docker** (optional, recommended for the local MariaDB 10.11 dev database) — or any MySQL 8 / MariaDB 10.11 server
- **Optional (site factory only):** an [OpenRouter](https://openrouter.ai/) API key, and a fine-grained GitHub token (`Contents: write`) if you want server-built sites pushed back to git automatically.

---

## Quick start: create a static client site (no database needed)

1. Install the root site-checking tools once:

   ```bash
   pnpm install
   npx playwright install chromium
   ```

2. Scaffold a new site from one of the four templates (`barber`, `beauty`, `cafe`, `services`):

   ```bash
   node scripts/new-site.mjs --slug my-barber --name "My Barber" --type barber
   ```

   Override the beacon host with `PUBLIC_APP_HOST` if you are using your own domain:

   ```bash
   PUBLIC_APP_HOST=admin.yourdomain.com node scripts/new-site.mjs --slug my-barber --name "My Barber" --type barber
   ```

3. Edit `sites/my-barber/index.html` and replace every `[[NEEDS INFO: ...]]` placeholder with real business details. Place photos inside `sites/my-barber/images/`.

4. Run the automated pre-flight checks (add `--webp` to convert heavy images to WebP):

   ```bash
   node scripts/check-site.mjs my-barber
   node scripts/check-site.mjs my-barber --webp
   ```

5. Preview sites include `<meta name="robots" content="noindex">`. Remove it once ready to go live:

   ```bash
   node scripts/new-site.mjs --slug my-barber --publish
   ```

See [`docs/NEW_CLIENT.md`](docs/NEW_CLIENT.md) and [`docs/CLIENT_SITE_GUIDE.md`](docs/CLIENT_SITE_GUIDE.md) for the full playbook.

---

## Quick start: run the admin panel locally

1. Clone the repository and start MariaDB:

   ```bash
   git clone https://github.com/Mukhammad-develop/pykk.git
   cd pykk
   docker compose up -d
   ```

   This starts MariaDB 10.11 on `localhost:3307` with the throwaway local credentials defined in [`docker-compose.yml`](docker-compose.yml).

2. Install dependencies inside `web/`:

   ```bash
   cd web
   pnpm install
   ```

3. Copy the env template and configure `web/.env.local`:

   ```bash
   cp .env.example .env.local
   ```

   Minimal local settings:

   ```env
   ROOT_DOMAIN=localhost
   PUBLIC_APP_HOST=admin.localhost
   DATABASE_URL=mysql://pykk:pykk-local-dev-password@localhost:3307/pykk
   SESSION_SECRET=<output of: openssl rand -hex 32>
   CRON_SECRET=<output of: openssl rand -hex 32>
   DEFAULT_PRICE_PENCE=499
   SITES_DIR=/absolute/path/to/pykk/sites
   ```

   > **Host routing note:** `localhost` and `127.0.0.1` resolve to the admin host. Setting `PUBLIC_APP_HOST=admin.localhost` enables single-host fallback so `/pay/*`, `/api/pv`, `/api/booking`, and `/pv.js` also work on `http://localhost:3000`.

4. Apply database migrations, create your admin login, and start the dev server:

   ```bash
   pnpm db:migrate
   pnpm admin:create
   pnpm dev
   ```

   Open `http://localhost:3000` and sign in with the email and password you just created. Health check lives at `http://localhost:3000/healthz`.

---

## Environment variables

Full template with comments lives at [`web/.env.example`](web/.env.example). Never commit `.env` or `.env.local`.

| Variable | Required | Description |
| --- | --- | --- |
| `ROOT_DOMAIN` | Yes | Base domain without protocol or `www` (e.g. `example.com`). |
| `PUBLIC_APP_HOST` | Yes | Host serving public routes (`/pay/*`, `/api/pv`, `/api/booking`, `/pv.js`). Set equal to `admin.<ROOT_DOMAIN>` if your host only attaches one domain per Node app. |
| `DATABASE_URL` | Yes | MySQL/MariaDB connection URI (`mysql://USER:PASSWORD@HOST:PORT/DBNAME`). |
| `SESSION_SECRET` | Yes | Random 64-char hex string (`openssl rand -hex 32`). |
| `CRON_SECRET` | Yes | Random 64-char hex string protecting `POST /internal/cron/daily`. |
| `DEFAULT_PRICE_PENCE` | Yes | Default monthly bond price in pence (e.g. `499` = £4.99). |
| `SITES_DIR` | Yes | Absolute path to `sites/` on disk (used by site builder and suspend/restore swaps). |
| `ADMIN_IP_ALLOWLIST` | No | Comma-separated IPs allowed into the admin panel. Empty = allow all. Never blocks `/pay/*`, `/api/pv`, `/api/booking`, `/pv.js`, `/healthz`, `/internal/*`, or `/api/client/*`. |
| `OPENROUTER_API_KEY` | No | Enables AI site drafting, screenshot critique, and edits via OpenRouter. Without it, the site factory falls back to the deterministic template renderer. |
| `OPENROUTER_MODEL` | No | Model slug used for drafting (defaults in `.env.example`). |
| `COUNCIL_MODELS` | No | Comma-separated OpenRouter model slugs for optional post-build review passes. |
| `SITE_BUILD_GITHUB_TOKEN` | No | Fine-grained GitHub PAT (`Contents: write`) so server-built sites commit and push back to git. |
| `EMAIL_API_KEY` / `EMAIL_FROM` | No | Reserved for optional email sending (empty = off). |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | No | Reserved for optional payment notifications (empty = off). |
| `STRIPE_WEBHOOK_SECRET` | No | Reserved for future Stripe webhooks (empty = off). |

---

## Scripts & testing

From the repo root (static site tools):

- `pnpm new-site --slug <slug> --name "<name>" --type <barber|beauty|cafe|services>` — scaffold a site (or add `--publish`)
- `pnpm check-site <slug> [--webp]` — validate HTML, links, anchors, image sizes, placeholders, phone widths, and accessibility

From `web/`:

- `pnpm dev` — start Next.js dev server
- `pnpm lint` — ESLint
- `pnpm typecheck` — `next typegen && tsc --noEmit`
- `pnpm test` — Vitest unit & DB integration tests (DB tests run when `DATABASE_URL` is set)
- `pnpm build` — production standalone build
- `pnpm bundle:server` — bundle `migrate.mjs` and `create-admin.mjs` via esbuild
- `pnpm db:generate` / `pnpm db:migrate` — generate or run Drizzle migrations
- `pnpm admin:create` — interactively create or reset an admin user
- `pnpm e2e` — run Playwright pay-page end-to-end test against a running standalone build

---

## Adapting a fork for your own business

Before deploying your own fork publicly, check these places:

1. **Homepage (`index.html`):** replace `FORM_ENDPOINT` (Formspree URL), `hello@pykk.uk`, and branding/copy with your own.
2. **Site-factory git remote (`web/src/lib/site-factory/git.ts`):** update the hardcoded repository URL (`github.com/Mukhammad-develop/pykk.git`) and commit author email to point at your fork.
3. **Deploy script (`scripts/update.sh`):** adjust `SITES_REPO`, `APP_DIR`, `APP_URL`, `HOMEPAGE_DIR`, and `ROOT_DOMAIN` at the top of the file.
4. **Default beacon host (`scripts/new-site.mjs`):** pass `PUBLIC_APP_HOST` or change the default fallback host.
5. **Sample folders (`sites/`):** remove or replace existing example/demo folders with your own client sites.

---

## Self-hosting & deployment

This repo is set up for **GitHub Actions + cPanel shared hosting (Node 22 + Passenger)** so you never build Next.js on a memory-limited server:

1. Pushing changes under `web/**` to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which lints, typechecks, runs tests against a MariaDB service container, runs the Playwright e2e test, builds `output: 'standalone'`, and publishes the ready-to-run app to the `deploy` branch.
2. On the server, running `bash ~/pykk/scripts/update.sh` pulls both branches, copies `index.html` to the homepage document root (backing up the previous copy to `index.html.bak`), runs database migrations, restarts Passenger, creates any missing client subdomains + starts AutoSSL via `uapi`, and checks `/healthz`.

Full click-by-click setup instructions live in [`docs/DEPLOY.md`](docs/DEPLOY.md).

---

## Security & architecture notes

- **No Next.js Server Actions:** all mutations use `fetch()` JSON POSTs to route handlers (with origin checking) because Server Action POSTs returned 404 on cPanel's Node 22 runtime.
- **Auth & sessions:** admin passwords use `argon2id`; sessions are opaque 32-byte tokens stored SHA-256 hashed in the database and revocable per device; logins are DB-rate-limited. Client portal logins use bearer tokens locked to a single business and CORS-restricted to `*.<ROOT_DOMAIN>`.
- **Never commit secrets:** `.gitignore` ignores `.env` and `.env.*` (keeping `.env.example`). If your host generates `.htaccess`, `.user.ini`, or `php.ini` files inside subdomain folders containing server paths, avoid committing them.
- **Found a vulnerability?** Please avoid posting sensitive details in a public issue — contact the repository owner privately via GitHub first.

---

## Contributing

1. Fork the repository and create a feature branch from `main`.
2. Keep changes focused and never commit secrets, `.env` files, real customer data, or database dumps.
3. Match existing conventions:
   - Client sites stay pure static HTML + CSS + minimal vanilla JS (no frameworks, CDNs, or external webfonts).
   - App mutations use JSON route handlers with origin validation (no Server Actions).
   - Copy in sites and docs uses UK English, and the client billing relationship is called a **bond**.
4. Run checks before opening a pull request:

   ```bash
   cd web && pnpm lint && pnpm typecheck && pnpm test
   ```

   And for any modified client site or template:

   ```bash
   node scripts/check-site.mjs <slug>
   ```

---

## Documentation

- [`docs/DEPLOY.md`](docs/DEPLOY.md) — server setup, cPanel configuration, updates & rollback
- [`docs/NEW_CLIENT.md`](docs/NEW_CLIENT.md) — checklist for launching a client website
- [`docs/CLIENT_SITE_GUIDE.md`](docs/CLIENT_SITE_GUIDE.md) — design rules, vocabulary, and required sections
- [`docs/ADMIN_BRIEF.md`](docs/ADMIN_BRIEF.md) — original admin panel specification
- [`PROGRESS.md`](PROGRESS.md) — completed phases and next steps
- [`DECISIONS.md`](DECISIONS.md) — technical architecture decisions and rationale

---

## Licence

No open-source `LICENSE` file has been added yet. Until the repository owner chooses and commits a licence (such as MIT or Apache-2.0), default copyright terms apply — please open an issue or contact the maintainer if you want clarification on reuse.

The homepage (`index.html`) redesign follows the audit and redline methodology from [`heydamir/unslop`](https://github.com/heydamir/unslop) by Damir Sokolovsky (`CC BY 4.0`).
