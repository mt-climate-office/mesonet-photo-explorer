# mesonet-photo-explorer

The Montana Mesonet Photo Explorer: a static MapLibre single-page app in `docs/`
(GitHub Pages root).

## House style

This app consumes mco-web-style (pinned + SRI in `docs/index.html`; currently
**v1.5.0**, with MapLibre GL **6.11.2** — check the tag in that file rather than trusting this line). Design tokens, a11y mandates, and interaction conventions: see
HOUSE-STYLE.md in https://github.com/mt-climate-office/mco-web-style — tokens
only (no raw hexes), `--accent` is fill-only, `aria-pressed` drives toggle
styling, canvas data needs a live region + sr-only table twin. To change shared
styling, change the kit and bump the pinned version here; never patch a local
copy.

App-local by deliberate kit decision (do NOT extract): the photo-mosaic
machinery, the station sheet's photo grid and the lightbox dialog, and the
branded PNG export. Since kit 0.9.0 these are the kit's — don't re-grow local
copies: the date steppers (`MCO.initStepper`, `.nav-btn.mco-step`), the
direction segments' `<select>` fallback (`MCO.initSegmentedFallback`), the
search combobox (`MCO.initSearchBox`), the social/tab titles
(`MCO.setSocialMeta` / `setPageTitle`), the announcer (`MCO.announce`), the
table twin (`MCO.srTable`), and the basemap failure fallback
(`MCO.map.watchBasemap`). Since kit 0.14.0 the station-photo layer is the
kit's too (`MCO.photos`, `photos/mco-photos.js`): the camera schedule, the
slot and direction rules, frame URLs, and the date / time / direction controls
(`MCO.photos.initPhotoControls`). Since kit 0.21.0 (family conformance) so are:
the station detail surface (`MCO.initSheet`: end-docked above compact; since
1.0.0 one state on compact, full height under the bar with the bar live, a
44px × as its only touch close; a photo opens the lightbox to enlarge it), the
`?station=` deep-link flight (`MCO.map.flyToAndOpen`), the first-visit intro
(`MCO.initInfoModal`'s `intro`, key `mco-photos-seen-intro`), and the one-row
phone bar (`data-rail="compact"`). The social card image is the
live `docs/assets/og-card.jpg`, not the kit's og-card. The four NDAWN stations (kit 1.5.0
`MCO.partnerStations`) fill their cells in semi-transparent gray (`--text-muted`):
they have no Mesonet camera and never will. A panel links to NDAWN in place of
photos.

Marked kit-overrides in this app:
- **No hillshade** — the photo mosaic is the figure; relief under opaque photo
  rasters would only show in the untiled west while competing with the imagery.
- **Map controls beside the end-docked sheet**: the attribution moves left of
  the open sheet above compact. The zoom group is top-left (kit 1.0.0
  default, Kyle 2026-11-13), clear of the end-docked sheet.
- `.control-label` keeps a base size and muted color (sentence case; the
  uppercase treatment was dropped in the 0.21.0 conformance pass).
- Between 641 and 1060px the bar may wrap to a second row (the kit tightens
  chrome there and the direction group is a `<select>`); the old `order` /
  `flex-basis` swap that lifted `.nav-meta` beside the brand is gone.

**Phone bar** (`.mco-navbar[data-rail="compact"]` + `MCO.initNavRail`; kit
1.0.0 layout): on a portrait phone the top bar is one row, badge · search ·
page tools · ☰ at the right edge, with everything else in a right drawer; on
a landscape phone the bar is the 56px rail at the RIGHT edge (badge, ☰,
search, help), the drawer opening beside it. **Page tools** (kit 1.1.0,
`.mco-bar-tools`, the bar's last child): share, export, theme and help. The
kit keeps them in the bar while they fit and moves all but help to a row at
the top of the drawer when they do not. **Time controls** are the kit's bottom control
bar (`.mco-controlbar#controlbar`, core wires it): the day stepper
(`#btn-rail-prev` / `#btn-rail-next`), the date/time readout `#rail-readout`
and the direction cycle `#btn-rail-dir`, docked at the bottom wherever the
bar is folded (portrait phones, and the bar folded above 640px) and at the
foot of the rail in short landscape. The desktop bar keeps the date input,
Time menu and Direction select (Kyle, 2026-11-12: the cycle is the phone
control, the select the desktop one). ← / → step the day from anywhere
(`initPhotoControls({arrowKeys: true})`, `?kbd=off` turns it off); inside the
open station panel and the lightbox the app's own ← / → step stations and
win (`preventDefault`). The app keeps only its drawer content (how its
control groups stack) and the hand-offs: `/` opens the drawer on the search
field, a search result closes it without restoring focus, Export / info
close it first. No floating legend, so no `MCO.initLegendDrawer`. This app
prototyped the rail (mco-web-style #38).

## Camera schedule source

Photo expectations come from the published camera schedule, not the Mesonet API:
`https://data2.climate.umt.edu/mesonet/photos/schedule/schedule.json` (`schema: 1`,
CORS `*`), written by `mesocam rollout publish` in the mesonet-cameras repo. Stations,
coordinates, status and `ace_grid` still come from the API at
`mesonet2.climate.umt.edu/api/...`.

**The kit reads it** (mco-web-style 0.14.0, `MCO.photos`; HOUSE-STYLE § "Station
photos"). This app no longer parses the schedule, builds the Time menu, picks
directions or converts Mountain time itself. What the kit does for it:

- `P.load(...)` parses the schedule into per-station view windows, once, with
  the audience filter applied as an allowlist. **Public: N, E, S, W over the full
  history** — `{fullHistory: true, since: PHOTOS_MIN_DATE}` (kit 0.15.0; website
  DECISIONS D16). The kit's default 2026-10-22 start (D7) is for the website's
  photo hero only; do not drop `fullHistory` here. Pre-cutover N and S (aimed at
  the pluviometer and the snow stake until 2026-10-21 16:00 MT) stay public and
  are labelled "North"/"South", as before. **Staff (`?internal=1` or
  `?view=internal`)**: `{internal: true, since: PHOTOS_MIN_DATE}`, every view but
  PARK. `PHOTOS_MIN_DATE` (2022-09-22) is the old API's network-wide start; the
  schedule's `first_month` reaches back to 2016-12 for a few stations, but
  coverage there is sparse. The internal flag is URL-only and unpersisted;
  `updateUrl` re-emits it.
- `P.isShotAt(schedule, sta, dir, date, time)` is **period-aware** (the slot's UTC
  instant picks the window), so history renders what was actually shot.
- `P.initPhotoControls` owns `#date-input`, `#time-input`, the two stepper pairs
  (navbar and rail) and the direction radio fieldset `#dir-btns` with its
  `#dir-select` fallback (1400px edge; 1700px in the staff view, whose eleven
  views do not fit as segments below 1639px). The Time menu is built per date from the
  schedule (a slot is offered when at least half of the shooting stations shoot it;
  today's slots inside the 30-minute lag are listed but disabled). Directions are
  limited to those some *placed* station shot at the slot (`stations:` option),
  except in the staff view: `allViews` (kit 1.3.0) offers every staff view at
  every time, picking a view the slot did not shoot moves the time to the
  nearest slot that day that did (the sky views are 9:00 only), and picking a
  time that did not shoot the view falls back to North (Kyle, 2026-11-23).
  Wanted time and direction are sticky across days. Initial state: `?date` /
  `?time` / `?dir` (validated) > the latest cleared slot, North.
- Moves the visitor did not ask for (a date before photos start, a time that day
  never offered or not in yet, a direction nobody shot) come back as rolls; the app
  toasts `P.rollMessage(r)` via `onRoll` (not during `?export=`).
- It does not write the URL: `updateUrl` merges `controls.params()` (`date`, `time`
  as `15` or `09:30`, `dir` only away from N). `onChange` refreshes the mosaic,
  deferring it while a day stepper is held (`STEP_SETTLE_MS`, `_pointerHeld`).
- Frame URLs are `P.frameUrl(schedule, sta, dir, ms, 'thumb'|'large')`, from the
  schedule's `patterns`.

`arrivals.json` is deliberately not read: as published it is a stale snapshot.

Known upstream data oddity (fix in mesonet-cameras `data/rollout.json`, not here): the
legacy period for `acebozem`, `acetosto`, `acemidwa` lists E/N/S/SNOW/W, but the store
(and the old API) has N/NS/S/SS for them, so in the staff view their sky views are
hidden and their E/W/SNOW cells render empty for old dates. Two schedule stations
(`acehammo`, `acerattl`) are not HydroMet/active in the API and so are never placed.

## Landing-slot fallback

The kit's `latestSlot` assumes a flat 30-minute processing lag, but the upstream
mesonet-cameras job publishes several times a day — so the newest expected slot
is empty right after it turns over and then fills in gradually (observed climbing
0% → 50% → 75% over minutes; a settled slot measures ~83%, the rest being cameras
that are simply offline).

`resolveInitialTimestep()` therefore probes a spread sample of stations before
the layers are added and picks the newest slot worth showing: it accepts a slot
at ≥60% of the sample, otherwise walks back up to 6 slots (`P.previousSlot`) and takes the most
complete one, landing with `controls.set(…, {silent: true})`. **It only runs when
neither `?date` nor `?time` is present** (`controls.pinned`) — an explicit or
shared URL is never silently moved. If a run lands on an unexpected
date, this is why; `?date=`/`?time=` pins it.

The probed crops go into `_cropCache`, so the render reuses them. `?export=`
benefits too, which is the point: the social card used to be regenerable as a
blank map.

## Deploying — read before you push

Pushing `main` **is a production deploy, on two URLs**: `.github/workflows/pages.yml`
deploys `docs/` to GitHub Pages, and the same page is reverse-proxied at
`mesonet.climate.umt.edu/photos/` (mesonet_app Caddyfile).

The same workflow redeploys every 6 hours with a fresh social card
(`docs/assets/og-card.jpg`, never committed).

This repo owns no AWS resources and no photo processing: the pipeline lives in
mesonet-cameras, the bucket in mco-aws (`stacks/mco-mesonet-bucket`), the CDN in
mco-data-cdn.

The card workflow (the kit's og-preview, `mode: download`) drives the live page headlessly via `?export=light&dir=W`
plus a 4-second delay before clicking `#btn-export`. That timing, the param, and
the button id are a contract — changing them silently breaks the social preview
in production.

## Verification

There is no CI for the page. Before any push, run the manual gates from
mco-web-style `MIGRATING.md` § "Verification recipe": `node --check docs/app.js`,
`npx html-validate@9 docs/index.html`, and the kit's `tools/verify/` harness
against this repo's committed `verify.config.mjs`, in Chromium AND WebKit, from
a kit checkout beside this one:

    node tools/verify/head.mjs       --root ../mesonet-photo-explorer --page docs/index.html
    node tools/verify/axe-matrix.mjs --config ../mesonet-photo-explorer/verify.config.mjs --root ../mesonet-photo-explorer
    node tools/verify/keyboard.mjs   --config ../mesonet-photo-explorer/verify.config.mjs --root ../mesonet-photo-explorer

(The older untracked `consumer-verify.mjs` still works for its extra probes.)
Gotchas that have cost time here:
- MapLibre 6 is ES-modules only: `MCO.map.loadMapLibre()` imports it and the
  one-line import map in `<head>` carries its SRI. The import map's CSP hash is
  the kit's published one and holds only while it is copied byte for byte;
  `worker-src` needs **both** `blob:` and `https://unpkg.com` or the basemap
  draws and nothing else does. The map is built in `initMap()`, after the
  library arrives; handlers that can run before it guard on `map`.
- The anti-flash script's sha256 in the CSP is this page's own: recompute it
  (MIGRATING.md § Gotchas, python recipe) after any change to that script.
- The harness's `renderEvidence` must be a **function**, not a string — a string
  predicate is `eval`'d in-page and the CSP has no `'unsafe-eval'`.
- (Resolved by kit 0.7.0.) axe's color-contrast rule used to fetch the
  cross-origin Google Fonts stylesheet and trip the CSP, so console checks had
  to run before axe or filter `fonts.googleapis.com`. The fonts are kit-hosted
  now and there is no Google Fonts stylesheet to fetch; if a CSP error shows up
  during an axe run again, it is real.
- `connect-src` must include `data:`: MapLibre fetches an `image` source's url,
  and every photo is a cover-cropped canvas data URL. Without it the entire
  mosaic silently fails to paint.
- Stations with no photo at the selected timestep produce an error response from
  CloudFront. Those console errors are expected and identical on production. The
  code depends on the CDN: **404** from `data2.climate.umt.edu` (its OAC holds
  `s3:ListBucket`, so S3 can answer `NoSuchKey`), but **403** from the old
  photo-explorer distribution, which couldn't list and so hid existence. The
  harness classifies them out by URL, not by status.
