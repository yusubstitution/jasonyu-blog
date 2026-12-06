# PROJECT_JOURNAL — Blog Migration (Squarespace → Hugo + GitHub Pages)

## Goal
Migrate www.jasonyu-explorations.com off Squarespace to a free, self-maintained Hugo site on GitHub Pages, preserving the original design language and URL structure.

## Status: Build complete, pending deployment

### 2026-06-12 — Initial build
- **Design extracted from live Squarespace site** (template "cinnamon-sepia"):
  - Headings: Manrope 500, letter-spacing -0.02em, line-height 1.2
  - Body: Poppins 400, line-height 1.5
  - Palette: bg hsl(0,0%,98%), text black, accent hsl(0,0%,86%), dark accent hsl(0,0%,11%)
  - Blog list: alternating side-by-side layout, meta on top (author • date), excerpts shown
- **Content migrated:** 8 blog posts + About + Let's Connect via `scripts/scrape.py`
  (parses Squarespace HTML + JSON-LD, converts to markdown, localizes 20MB of images).
  Only the involution post had tags on the original site — confirmed via Squarespace JSON API.
- **Theme:** hand-written, no external theme dependency. 5 templates + 1 CSS file (~200 lines).
- **URLs preserved:** `/blog/<slug>/`, `/about/`, `/lets-connect/` match the original site
  (tag pages moved from `/blog/tag/X` to `/tags/x/` — minor, low traffic).
- **Verified:** local build + visual check of homepage, post page, about page vs original.

## Technical decisions
- Layouts live in `site/layouts/` directly (no theme folder) — simplest to maintain solo.
- Used `curl` for scraping instead of Python requests (corporate SSL inspection breaks Python certs).
- Homepage thumbnail = first image in each post (matches original behavior, no extra front matter).
- GitHub Actions deploy (not docs/ folder) so source and built site stay separate.

## Remaining steps (need Jason)
1. Create GitHub repo + push (`gh repo create` or github.com).
2. Repo Settings → Pages → Source: GitHub Actions.
3. Verify site on `<username>.github.io/<repo>` URL.
4. DNS cutover: CNAME `www` → `<username>.github.io`, set custom domain in Pages settings.
5. Decide on "Let's Connect" contact form: original Squarespace form doesn't carry over.
   Options: Formspree free tier, or just link LinkedIn/email.
6. After cutover: cancel Squarespace subscription (keep until DNS verified!).

### 2026-06-12 — Template iteration (Jason feedback)
- Homepage: featured hero (latest post, large) + card grid of earlier posts.
  Decided AGAINST homepage = full latest post (duplicate content, no overview).
- Removed Let's Connect page and nav entry (contact form question now moot).
- Footer: rotating quotes pulled from Jason's own posts (config: [[params.quotes]]
  in hugo.toml, random start, 8s fade rotation). Replaced redundant LinkedIn icon.
- Added prev/next article navigation on posts (earlier today).

### 2026-12-06 — Brought into the monorepo as project 15
- Repo + Pages deploy already existed and were live (steps 1–3 of "Remaining steps"
  above were done at some point after June — confirmed via `gh api .../pages` and
  `gh run list`: latest successful deploy 2026-07-20, 9 posts now live, up from 8).
- Cloned `yusubstitution/jasonyu-blog` into `15 - Personal Blog/` here so it shows up
  as a normal project folder. It keeps its own `.git`/remote (same pattern as
  `12 - Melodica Music Arranger` and `13 - Gods Eye View`), so it's gitignored from
  the monorepo rather than double-tracked — see `/15 - Personal Blog/` entry added
  to the monorepo's root `.gitignore`.
- Verified `hugo` (v0.163.1, Homebrew) builds the site cleanly from `site/` — 31 pages,
  no errors, one deprecation warning (`languageCode` → `locale`, cosmetic, not fixed).
- **#4 DNS cutover — DONE.** Jason deleted the "Squarespace Defaults" DNS preset and
  added custom records: `A @ → 198.49.23.145` (apex unchanged, still Squarespace) and
  `CNAME www → yusubstitution.github.io` (new). Custom domain set on GitHub Pages via
  `gh api -X PUT repos/.../pages -f cname=www.jasonyu-explorations.com`, `CNAME` file
  added to `site/static/`, pushed to `main`. DNS propagated within minutes; GitHub
  issued the HTTPS cert almost immediately. Verified: `https://www.jasonyu-explorations.com/`
  returns 200 with a valid cert; old subpath URL now 301-redirects to the custom domain.
  Re-enabled `https_enforced` on Pages (GitHub resets it to false whenever a new
  custom domain is set).
- **#6 Cancel Squarespace subscription — DONE.** Confirmed the website plan
  ("Basic," $228/yr) and the domain registration are genuinely billed separately —
  Squarespace's "Free custom domain" plan perk was a red herring; the domain has its
  own standalone registration, confirmed via the account's top-level **Domains** tab
  (the authoritative view — registry expiration **Jan 9, 2028**, $20/yr, auto-renew/
  WHOIS-privacy/domain-lock all on). A different "Domains" sub-tab nested under the
  Website product showed a slightly different date (Dec 25, 2027) and caused
  confusion — that one is just the site's view into it, not the source of truth.
  Website subscription cancelled; it'll stop (not auto-renew) around Jan 3, 2027,
  which is moot since the live site is fully on GitHub Pages already. Domain
  untouched, no transfer needed ($20/yr is already a fair/non-marked-up rate).
- **#5 Let's Connect / contact form — DONE.** Turned out About page still had a
  live dead link (`/contact-me`, 404) left over from June's page removal. Decided
  against a Formspree form for a low-traffic personal blog; repointed the link to
  LinkedIn instead. Verified live.

## Status: migration fully complete — DNS live, Squarespace cancelled, no open items
