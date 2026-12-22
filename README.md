# library-rea

Reverse-engineering workspace for **[Interaction Library · Jungik Lee](https://library.jjangik.kr/)**.

This repository collects network captures, a recovered site dump, and a written reverse-engineering report for the target site. The goal is to document how the site works (structure, assets, runtime behavior, and interaction modules) based on observed evidence.

## Repository contents

| Path | Description |
|---|---|
| `REVERSE-ENGINEERING-library.jjangik.kr.md` | Main reverse-engineering report (architecture, routing, runtime contract, and per-interaction notes). |
| `library.jjangik.kr.har` | Original HAR network capture (malformed/truncated). |
| `library.jjangik.kr.repaired.har` | Repaired/trimmed HAR with recovered entries (partial coverage). |
| `library.jjangik.kr.playwright.har` | Playwright-captured HAR. |
| `library.jjangik.kr.playwright.full.har` | Larger Playwright-captured HAR. |
| `site_dump/` | Static assets fetched from the live site for analysis (HTML/CSS/JS/fonts/images/interaction modules). |
| `package.json` / `package-lock.json` | Local tooling metadata (Playwright dev dependency used for capture). |

## Target summary

`library.jjangik.kr` is a static, single-page 3D bookshelf/desk showcase built with **Three.js** (and GSAP). It presents 11 small interaction experiments as books/notebooks. No first-party application backend/API was observed in the captured traffic; requests are for static assets plus Google Analytics.

Key observations (see the report for details):
- Entry point: `site_dump/index.html` bootstraps the scene and loads `shelf.js`.
- Core runtime: `site_dump/shelf.js` (scene, navigation/hash routing, lazy interaction mounting).
- Interaction registry: `site_dump/interactions/registry.js` (11 modules under `site_dump/interactions/*`).
- Shared helpers: `site_dump/interactions/_shared/`.
- Persistence/telemetry observed: `localStorage` key `library:sound` and GA4 events (`page_view`, `scroll`, `sound`, `email_click`, `sample_enter`, `notebook_open`).

## The report

Read the full analysis here:

- [`REVERSE-ENGINEERING-library.jjangik.kr.md`](./REVERSE-ENGINEERING-library.jjangik.kr.md)

## Notes

- The original HAR is truncated/malformed; `library.jjangik.kr.repaired.har` was produced by trimming to the last parseable entry boundary (partial coverage).
- `node_modules/` is not intended to be committed; a `.gitignore` is included. If dependencies were committed previously, remove them from tracking with `git rm -r --cached node_modules`.
- This repository is for analysis/documentation purposes. All rights to the original site content and assets belong to their respective owner (Jungik Lee / library.jjangik.kr).

## Local image replacements

Numbered local image slots are documented in [`site_dump/IMAGE-MOCKUPS.md`](./site_dump/IMAGE-MOCKUPS.md). Replace each `N.contoh` placeholder by adding your own PNG as `N.png` in the same folder. The site requests only the `.png` names; the `.contoh` files are text placeholders.

## Local inspection

The dumped site is static. To browse the captured assets locally, serve `site_dump/` with any static file server, for example:

```bash
npx serve site_dump
# or
python3 -m http.server -d site_dump 8080
```

> Some features may behave differently when not served from the original origin (and external CDN/analytics requests may be unavailable offline).
