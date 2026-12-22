# Reverse Engineering Report — `https://library.jjangik.kr/`

**Date:** 2026-12-22  
**Scope:** Total reverse engineering using the live site assets + the provided `.har` network capture in the workspace.

## 1. Evidence / Inputs

- **Live site (fetched for analysis):** `https://library.jjangik.kr/` (static assets downloaded into `/root/project/site_dump/`).
- **Network capture:** `/root/project/library.jjangik.kr.har` (7,797,832 bytes, HAR 1.2 / WebInspector).
- **HAR status:** **Truncated/malformed JSON**. REA `inspect_web_network_capture` rejected it as malformed (`invalid_request/invalid_input`, “HAR is malformed JSON”) with partial observation SHA-256 `ecc5db565554423ebb3e815036b5a9a4dd35eafefd1045477f7b86f1731cd03c`.
- **Salvage performed:** Repaired by trimming to the last parseable entry boundary (`/tmp/opencode/library.repaired.har`). **97 entries recovered**. Raw file contained ~570 URL occurrences, so recovered HAR is **partial coverage** (but consistent with the live asset map).

## 2. High-Level Product

**“Interaction Library · Jungik Lee”** is a single-page, no-backend 3D bookshelf/desk showcase (Three.js) containing 11 small interaction experiments presented as notebooks/books on a shelf. Users can browse the shelf (and alternate views), open a book to run an interaction (spread/full), and view About/Contact information.

Observed copy (from `shelf.js`):
- About: “Whenever I had a spare moment, I built small samples of interactions I wanted to try, the way you jot ideas in a notebook. None of them made it into a real product; they just sat on my server. So I gathered a few and gave them a shelf: an interaction library.”
- Contact: “Hello.” + `jjangikk@gmail.com`
- Rights: “Copyright © Jungik Lee. All rights reserved.”

## 3. Network / Runtime Surface

**No application API/backend observed.** Traffic is static asset delivery + Google Analytics.

| Kind | Evidence |
|---|---|
| First-party static (library.jjangik.kr) | `index.html`, `shelf.css?v=177`, `shelf.js?v=316`, `marks.js?v=10`, `sound.js?v=4`, `interactions/registry.js?v=92`, 11 `interactions/*/index.js` (versioned), shared `_shared/{stage.js?v=7,stage2d.js?v=2,stage.css,hand.js?v=6,captions.js?v=1}`, per-interaction `style.css`/`data.js`/`art.js`, photos `interactions/infinite-2d-grid/photos/*-s.webp` (+ full-size refs in code), `print/window-seat.webp`, `rug/words.png`, `rug/words-tall.png`, `clock/words.png`, `interactions/light-table/still.webp`, `interactions/strung-type/still.webp`, `favicon.svg?v=2`, Pretendard font CSS + subset WOFF2. |
| CDN deps (3rd party) | `cdn.jsdelivr.net`: `gsap@3.12.5` (`gsap.min.js`, `Observer.min.js`), `three@0.160.0` (`three.module.min.js`, `examples/jsm/geometries/RoundedBoxGeometry.js`, `examples/jsm/utils/BufferGeometryUtils.js`). |
| Analytics | GTM/GA4 loader `https://www.googletagmanager.com/gtag/js?id=G-PSBJ7YNKP6` (only when `window.GA_ID` is set and hostname is `library.jjangik.kr`). Repaired HAR shows POST `https://www.google-analytics.com/g/collect?...` (204) for `page_view` and `scroll` (`percent_scrolled=90`). |
| Methods/statuses (recovered) | GET 200/304 for assets; POST 204 to `google-analytics.com/g/collect`; no first-party XHR/fetch app endpoint observed. |

### Storage / privacy-relevant behavior
- `localStorage` key `library:sound` stores sound preference (`sound.js`).
- GA events emitted via `window.gtag("event", ...)` (observed: `sound`, `email_click`, `sample_enter`, `notebook_open`).
- No auth/session/backend endpoints observed.

## 4. Entry / Bootstrap (`index.html`)

- **Metadata/SEO:** Title “Interaction Library · Jungik Lee”; description/OG/Twitter metadata; OG image `https://library.jjangik.kr/og.png`; canonical `https://library.jjangik.kr/`; theme color `#12100e`; favicon `/favicon.svg?v=2`.
- **Performance hints:** preconnect/dns-prefetch to `cdn.jsdelivr.net`; modulepreloads for Three/addons and `shelf.js`; preloads for Pretendard CSS/font subset and `shelf.css`.
- **Import map:** `three` -> jsDelivr Three 0.160.0; `three/addons/` -> jsDelivr examples/jsm.
- **Scripts:** GSAP + Observer (defer, CDN), then `./shelf.js?v=316` (module).
- **Initial DOM/UI:** curtain (`#curtain`, `#curtainCount`, line), `#room` canvas, vignette/grain, `#label`, `#cards/#tiles`, close button, `#inHint`, sound toggle (`#sound`), view toggles (`#views` grid/stack), menu (`about`/`contact`), mark link to `jjangik.kr`, `#cursorTag`, `#rows`, and a keyboard/screen-reader `.plain` text block (sample list + about + mailto contact).
- **Intro param:** `?intro=a|curtain` toggles named curtain class/intro behavior.

## 5. Core Runtime Architecture (`shelf.js`)

`shelf.js` is a large minified/bundled Three.js controller (single-line, mangled symbols). Behavior below is inferred from readable strings, config objects, and control-flow anchors.

### 5.1 Boot / loading
- Imports: Three, `RoundedBoxGeometry`, `mergeGeometries`, registry, marks, sound.
- URL params: `intro` (`curtain`/`a`; deep-linked hash can skip curtain opening), `paper=kraft|mix`, `lite` (coarse pointer / width < 760 / `?lite`), `calm` (prefers-reduced-motion / `?calm`), `old`.
- Curtain/opening: progress count/line, preloads/mounts interactions, animates opening camera/book; adds body/html classes (`has-opening`, `is-opening`, `is-ready`, `ui-in`, etc.).
- Builds WebGL scene: renderer/camera/lights/room props (desk/shelf/rug/paper/clock/prints/books) and per-interaction book/card entries from registry.

### 5.2 Scene/content model (inferred)
- Each interaction entry has metadata, DOM container, Three object/cover/still state, and transition state for spread/full/list/card.
- Decorative assets/configs referenced: clock (`clock/words.png`), rug (`rug/words.png`, `rug/words-tall.png`), paper/print (`print/window-seat.webp`, paper tone sets, `paper=kraft|mix`), lamp/fill/bounce lighting.
- `marks.js` draws instruction glyphs/hands (`KINDS`: `drag, move, scroll, hold, circle, throw, draw, pinch, pass, sideways`) with per-kind motion.
- `sound.js` preloads MP3s (`./sounds/{riffle-a, riffle-b, riffle-c, close-book, put-away-book, pg1, pg3, pg9, pg12, pg15}.mp3`), randomizes variant/rate/gain, persists preference in `localStorage` (`library:sound`), resumes AudioContext on gesture, pauses on `visibilitychange`.

### 5.3 Navigation / state machine (observed)
- **Hash routing:** `#lowercased-name` (also matches id). Initial route from `location.hash`; hash normalized with `replaceState`.
- **`popstate`:** hash -> open matching interaction; no hash -> close active reading/full view / return.
- **Open (`jt`):** ensures module loaded (`wa`), warms/captures preview, emits GA `notebook_open`, animates to spread/full, pushes hash.
- **Enter full reading (`uo`):** sets reading state, emits GA `sample_enter`, pushes hash.
- **Close/return (`mo`/`wo`/`Bs`):** stops preview/active, animates to shelf/full/list, replaces state to pathname on close.
- **Mount (`wa`):** lazy dynamic `import()` via `entry.loader()`, `mount(el,{onClose:mo})`, then idle warm-up capture loop (`i0`) until `handle.settled` (pauses during transitions/hidden).
- **Unmount (`s0`):** defensive `handle.unmount()`.
- **Body/view states observed:** `is-in`, `is-reading`, `is-long`, `is-leaving-shelf`, `is-showing`, `is-holding`, `is-listed`, `is-tagged`, `is-used`, `is-ready`; `data-shown` for about/contact.
- **Interaction affordances:** hover/raycast, card tilt/hold/drag, cursor tag/tether, list rows/covers, close button, sound toggle.
- **Accessibility/plain fallback:** `.plain` block exposes real sample/about/contact links (including `mailto:`).

### 5.4 Interaction runtime contract

Modules export `meta` and `mount` (from registry/usage). `mount(container, {onClose})` returns a handle used by shelf:
- `setActive(bool)`, `setRunning(bool)`, `setPreview(bool)`, `rest()`, `capture(scale?) -> canvas`, `unmount()`
- getters: `settled`, `moving`, optional `tips`, optional `ground`
- some modules expose extras (`assemble`, `speed`, `at`, `view`, etc.) used opportunistically.

## 6. Shared Helpers

- **`_shared/stage.js` (Three.js / orthographic):** creates `.ixs` mount/hint DOM, scene/camera/WebGL renderer, resize handling, RAF loop, active/preview/running lifecycle, DPR-scaled `capture()`, idle settle wait on deactivation, `tips()` hook, font-aware texture redraw (`P`).
- **`_shared/stage2d.js` (2D canvas):** analogous lifecycle for canvas demos; utilities `clamp`, `smooth`, `follow`, `EASE`, `rng`, `tracker`, `loadImage`, `photoUrl`; photo path helper to `../infinite-2d-grid/photos/{nn}{-s}.webp`.
- **`_shared/hand.js`:** scripted pointer/drag/scroll hand demos (`pointerHand`, `dragHand`, `scrollHand`, `tipsOf`) used for previews/tips.
- **`_shared/captions.js`:** caption/title map (`CAPTIONS`) and named sets (`SETS`) used by modules.
- **`_shared/stage.css`:** shared interaction hint/active styling.

## 7. Interaction Inventory (11)

Source: `interactions/registry.js` (dynamic imports per module).

| # | ID / hash-name | Module | Category (meta) | Behavior (from source) |
|---|---|---|---|---|
| 1 | `infinite-2d-grid` | `interactions/infinite-2d-grid/index.js` | Layout · Drag | DOM tile grid (not Three) in `.grid-viewport`; lazy-loads photo images from `./photos/{file}{-s}.webp` using `data.js` (48 items, tones/tags) and captions. Draggable/inertial endless 2D panning, loader bar/percent, responsive tile sizes, pointer/hold cursor states. |
| 2 | `cursor-wake` | `interactions/cursor-wake/index.js` | Three.js · Cursor · No click | Orthographic Three wall of poster cards (art from `velocity-reel/art.next.js`, `HUNG`). Pointer movement pushes posters via velocity/spring displacement; resting dwell opens/zooms a poster with progress ring; preview hand. Custom shader for rounded mask, chromatic split, dim/alpha, cursor ring. |
| 3 | `velocity-reel` | `interactions/velocity-reel/index.js` | Three.js · Scroll speed · Shader | Vertical photo reel (`SETS.skew` + captions/tones). Scroll/wheel/drag velocity drives shader distortion/stretch/trail; settles to frame and reveals title treatment. Uses image textures + Three shaders; scroll-hand demo. |
| 4 | `depth-scroll` | `interactions/depth-scroll/index.js` | Three.js · Scroll as depth | Scroll moves travel forward through photos hung in depth. Pointer lean/parallax; depth-based scale/position/fade; caption cards; scroll-hand demo. |
| 5 | `index-lens` | `interactions/index-lens/index.js` | Three.js · Hover position · Type | Title index where cursor acts as magnifier: hovered line swells, neighbors shift, corresponding photo follows as lens card. Uses title textures (`velocity-reel/art.js`) + photos; pointer-hand demo. |
| 6 | `scroll-bend` | `interactions/scroll-bend/index.js` | Three.js · Scroll speed · Shader | Speed-bent list/column: bends away near viewport middle and bows sheets in travel direction; settles flat. Plate/line canvases (`art.js`) + photo textures + custom bend vertex/fragment shader; scroll-hand demo. |
| 7 | `zoom-mosaic` | `interactions/zoom-mosaic/index.js` | Canvas · Zoom · Mosaic | Distant mosaic approximates one image from many photo tiles; zoom reveals actual photos/captions. Wheel/pinch/drag/gesture camera with animated glide; tone-matching tile selection; loads small/full photo variants. |
| 8 | `spiral-wind` | `interactions/spiral-wind/index.js` | Canvas · Circling · Perspective | Spiral of record/sleeve images spun by circular drag/scroll/keys; momentum + settle snaps to item; front record can slide/turn on settle. Perspective projection + preview hand. |
| 9 | `light-table` | `interactions/light-table/index.js` | Canvas · Throw · Friction | Prints on a light table: pick/drag/throw with swing from grab point, slide friction, collision/glow/light effects, lift/land animation. Uses photo canvases and color extraction for glow. |
| 10 | `photo-draw` | `interactions/photo-draw/index.js` | Canvas · Drawing · Place | Draw a line; photos open out along it, tinted by position; later shrink/fade. Pointer drawing + scripted demo strokes; uses shared photo assets/captions. |
| 11 | `strung-type` | `interactions/strung-type/index.js` | Canvas · Strumming · Springs | “INTERACTION / LIBRARY” rendered as single-stroke vector letter wires. Letters lean/drift; fast pointer strum plucks segments (spring/mass vibration, color/ring decay). |

**Shared data/assets:** `infinite-2d-grid/data.js` (48 photo entries, tone palettes) and `photos/*` reused across modules; `captions.js` provides titles/sets; `velocity-reel/art*.js` used by cursor-wake/index-lens/velocity-reel/scroll-bend.

## 8. Visual / UI / UX Notes

- **Design tokens:** Pretendard Variable sans; warm ink/halo palette (`--fg #f1ece2`, dark bg `#0b0a09`); vignette + grain overlays (grain disabled in `html.lite`).
- **Interaction hint pattern:** `.ixs-hint`/module hint shown while active, hidden after movement (`has-moved`).
- **Responsive/coarse handling:** `lite` mode, pointer-coarse/media-query adjustments, `touch-action: none` on stage/canvas.
- **Accessibility:** `.plain` text fallback with real content/links; labeled controls (`aria-label`, `aria-pressed`); focus-visible styles; reduced-motion support (`prefers-reduced-motion` / `?calm`).

## 9. Notable Implementation Details

- **Performance-oriented loading:** modulepreload/importmap, versioned assets, lazy dynamic `import()` per interaction, idle pre-capture/warmup of frames (`capture()` at reduced DPR) for stills/cards, DPR capping.
- **Preview/demo support:** interactions support scripted hand demos (`_shared/hand.js`) and `tips()` for shelf preview cues.
- **Stateful deep-linking:** hash per interaction name; URL params control intro/paper/lite/calm.
- **Defensive lifecycle:** guarded unmount; retry load (`?again=` counter) on mount failure; reload fallback in one path.
- **Minification:** `shelf.js` is heavily minified (mangled names); analysis is evidence-based on strings/control anchors rather than full symbol-level decompilation.

## 10. Gaps / Unknowns

- **HAR incomplete:** original capture malformed/truncated; repaired HAR has 97 entries (89 library.jjangik.kr, 5 cdn.jsdelivr.net, 2 google-analytics, 1 googletagmanager). Missing tail may contain additional requests (more photos/fonts/audio/etc.).
- **Not fully mirrored locally:** key JS/CSS/data/art modules were fetched; not all photo binaries, font binaries, rug/clock/print images, mp3 audio, or `og.png` were downloaded into `site_dump/`.
- **`shelf.js` not fully deobfuscated:** exact camera math/transition graph and some internal names remain inferred. Observable contract/routes/events/assets/states are evidenced.
- **Audio binaries not inspected:** `sound.js` references `./sounds/*.mp3` files, but no mp3 requests appeared in the recovered HAR slice; they are expected runtime assets when sound is enabled.

## 11. Local Analysis Artifacts

- `/root/project/library.jjangik.kr.har` — original (malformed/truncated) capture.
- `/tmp/opencode/library.repaired.har` — salvaged/parseable partial HAR (97 entries).
- `/root/project/site_dump/` — downloaded site assets used for analysis (HTML/CSS/JS/data/art subset).
