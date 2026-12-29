# CHANGELOG.md

All notable changes to this repository will be documented in this file.

## 2026-12-29

### Changed
- `privacy-valtaur.html` replaces `privacy-vestia.html`: the page now says Valtaur, and the policy matches the first App Store version: no account, Firebase, Sentry or marketing email. It lists what leaves the device. The old URL redirects, because the 0.8.0 app links to it.

## 2026-12-16

### Added
- A light theme that follows the system setting (`prefers-color-scheme`). The lens stays dark. Both themes use new tokens in `assets/styles.css` (type scale, spacing, tints).
- `favicon.ico`, `site.webmanifest` and 192/512px app icons, made from the aperture mark. All pages link them.
- App cards show screenshots where an app has them. Released apps show App Store and Google Play badges on the card.

### Changed
- App icons are now 512px WebP, taken from each app repo (WildFocus, MealCart, GhostSet, Valtaur). StayLock keeps its old icon: no repo to take it from.
- Vestia is shown as **Valtaur** (new name and icon). The slug stays `vestia`, so URLs and the privacy page do not move.
- The Open Graph image is regenerated without Tick; `?v=` bumped on every page.
- Nav and cards use the fluid type scale. The compact lens on `apps.html` no longer widens the page at 375px.

### Removed
- Tick: its catalog entry, `apps/tick.html`, its icon and its sitemap line. `privacy-tick.html` stays, because the Tick preview build links to it.

## 2026-12-11

### Added
- `privacy-vestia.html`: Vestia's privacy policy (from `vestia-ios` `docs/privacy.md`), in the privacy shell. The vestia entry in `assets/apps.json` links to it, and `sitemap.xml` lists it. The Vestia paywall links here.

## 2026-11-19

### Changed
- `assets/apps.json`: the vestia entry names its fleet repo (`"repo": "vestia-portfolio-manager"`), so studio's Sync page matches it instead of reporting it missing.

## 2026-10-10

### Added
- Root `CLAUDE.md` pointer; `.claude/CLAUDE.md` now points to `AGENTS.md` (the `.github/copilot-instructions.md` it named doesn't exist).

## 2026-10-09

### Fixed
- The WildFocus icon (`assets/app-icons/wildfocus.jpeg`) no longer has black corners inside the rounded card and detail icons. It is now the full-bleed 384 × 384 icon from WildFocus (focalstudio/WildFocus#313), replacing the old 384 × 383 copy of art that had a rounded tile with black corners baked in.

## 2026-10-06

### Fixed
- The privacy and terms pages (`privacy-policy.html`, `privacy-mealcart.html`, `terms.html`) now use the dark optical-lab style instead of the old cream look (#20). They use the template's privacy shell: sticky nav with the aperture mark, an app heading, a surface card, and no web fonts or third-party requests. The text and every `id` (MealCart's `#delete` included) are unchanged. `privacy-policy-template.html` is synced with the template's restyled fallback.

### Added
- StayLock app page copy: a description, problem/solution and five "What's coming" features, drafted from the tagline. It makes no privacy promises until StayLock has a privacy policy.
- The catalog reads without JavaScript. `scripts/build-app-pages.mjs` prerenders the catalog cards, home stats and pipeline counts into `index.html` / `apps.html` with `catalogHtml()` / `statsHtml()` from `assets/script.js`. The browser keeps the static cards while their `data-prerendered` hash matches `apps.json`, so they don't fade in twice, and re-renders them when it doesn't. If `apps.json` fails to load, the static catalog stays instead of an error. `app-pages.yml` commits both pages with the rest.
- JSON-LD: `Organization` + `WebSite` on the home page, and `MobileApplication` on every app page (store links once released).
- `robots.txt` and a generated `sitemap.xml`. `scripts/build-app-pages.mjs` writes the sitemap from `apps.json` (app pages and on-site privacy policies), and `app-pages.yml` commits it with the pages. `robots.txt` keeps crawlers off `privacy-policy-template.html`.
- `rel="canonical"` on the home, catalog and contact pages.
- `apple-touch-icon.png` (180×180) for iOS home screens.

### Fixed
- App page meta descriptions put a full stop after a tagline that has none ("Tick: A beautiful clock for your desk. A Focal Studio app.").
- Twitter card tags use `name=` instead of `property=`.

### Removed
- Unused `assets/wildfocus-{1,2,3}.png` placeholders and `assets/icons/{reddit,tiktok}.svg`.

### Added
- Static, crawlable app pages: `apps/<slug>.html`, with each app's own title, description, canonical, Open Graph / Twitter tags and full page content (#22). `scripts/build-app-pages.mjs` builds them from `apps.json`, using `app.html` as the shell and the same `detailHtml()` in `assets/script.js` that renders `app.html?app=<slug>`, so the two can't drift. `app-pages.yml` regenerates them on `main` and opens a bot PR.

### Changed
- Catalog cards and the lens link to `apps/<slug>.html`. `app.html?app=<slug>` still works and sets its `canonical` to the static page.
- `app-wildfocus.html` now redirects to `apps/wildfocus.html`.

### Changed
- New headline: **"One thing at a time."** It means you focus on one task, each app does one job, and the studio builds one app at a time. The hero subtitle now says so, and drops "No accounts. No tracking.", which isn't true of every app.
- The social preview image carries the new headline and an "Explore the apps →" call to action.

### Fixed
- `og:image` / `twitter:image` URLs carry `?v=20261006`, so preview services re-fetch the new image instead of serving their cached copy.
- `og:site_name` ("Focal Studio") added to every page with Open Graph tags (opengraph.xyz warning).

### Added
- Social preview image (`assets/brand/og-image.png`, 1200×630) with `og:image` / `twitter:image` on every page. It's generated from `og-image.html` by `scripts/render-og.mjs`, which reads `apps.json` (#17).
- App pages for MealCart, Vestia and Tick: a description and features sourced from each app's repo, plus MealCart's problem/solution (#18). Coming-soon pages now title their features "What's coming" and always keep the Notify-me panel.
- Branded `404.html` with absolute paths, so it works at nested URLs (#19).

### Changed
- `apps.json` is fetched from an absolute path (`/assets/apps.json`), so pages served at nested URLs, like the 404, still load it.
- A tagline gets a full stop before an app's description on its page, and incomplete feature grids no longer show a filled empty cell.

### Fixed
- `store-watch.yml` opens its PR with the Focal Studio Cross-Repo Bot token instead of `GITHUB_TOKEN`. The org blocks `GITHUB_TOKEN` from creating PRs, which greys out the repo setting, so the watcher could find a release but not report it. Bot PRs also trigger `validate.yml`.

## 2026-10-05

### Added
- Dark "optical lab" redesign: aperture brand mark and favicon, Geist / Geist Mono / Instrument Serif type, and design tokens in `assets/styles.css`.
- Hero **app orbit**: app icons circle the aperture logo on tilted rings, with released apps inside and coming-soon apps on the dashed outer ring. It has depth, pauses on hover or focus, sleeps when off-screen, and stays static with reduced motion.
- One-time **lens-focus intro** (once per session, skipped with reduced motion).
- `assets/apps.json`: the single source of truth for every app surface. `app.html?app=<slug>` renders any app's page from it.
- `apps.html` catalog with status filters, plus home stats and pipeline counts computed from the data.
- `scripts/validate-apps.mjs` and the `validate.yml` workflow.
- `scripts/check-stores.mjs` and the daily `store-watch.yml` workflow. It opens a PR when an app appears on the App Store under the studio's developer account (`studio.appStoreDeveloperIds`). Google Play is not watched.
- Unlinked "Coming soon on Google Play" badge on released Android apps until `playStoreUrl` is set by hand.
- `scripts/register-app.mjs`, the catalog side of the template's `register-website.yml` workflow.
- `.claude/skills/site-apps` project skill for editing catalog entries with Claude Code.

### Changed
- `app-wildfocus.html` is now a redirect to `app.html?app=wildfocus`.
- WildFocus now links to its real App Store listing; the placeholder Google Play link is gone.
- Vestia's tagline now describes the actual app (rules-based investing), and its IDs are now `com.focalstudio.vestia`. The old `com.vestia.app` belongs to another developer's App Store app (focalstudio/vestia-portfolio-manager#71).
- App icons resized to 384px (4.6 MB → 0.45 MB).
- README rewritten around the automated catalog workflow.

### Removed
- The scrolling app ticker strip (replaced by the orbit).

## 2026-05-06

### Added
- Added a global three-lane app carousel strip to all site pages, powered by shared app metadata in `assets/script.js`.
- Added dedicated app icon storage under `assets/app-icons/` with the first shared `WildFocus` SVG icon.
- Added `AGENTS.md` at the repository root and `assets/AGENTS.md` for directory-specific agent guidance.
- Added `README.md` with repository overview, editing workflow, validation notes, and carousel image update instructions.

### Changed
- Updated `apps.html` with stable anchor targets so shared catalog links can jump to the correct app and status sections.
- Extended `assets/styles.css` with shared carousel layout, responsive behavior, hover/focus treatment, and reduced-motion handling.
- Seeded the carousel and `apps.html` with placeholder app entries so each lane can be tested with multiple items.
- Updated hash-based app navigation so carousel links recenter the target app card within the viewport on `apps.html`.
- Switched the carousel to smaller square image-only tiles, pointed WildFocus at the real JPEG asset, and replaced visible placeholder cards with commented templates.
- Simplified carousel and catalog headings, and resized the lane layout so In Dev and Coming Soon show one tile at a time while Released uses the remaining space.

### Fixed
- Fixed broken footer copyright markup in `app-wildfocus.html` and `privacy-policy.html`.
- Added cache-busting query strings to shared CSS and JS includes so carousel updates do not get stuck behind stale browser assets.
