# Kryon site

Static site for kryonlabs.com, deployed to the Cloudflare Pages project
`kryon` with `npx wrangler@4.152.0 pages deploy STAGING --project-name=kryon
--branch=master --commit-hash=SHA`.

- `index.html`: the live apps, the app list and the build steps.
- `live/`: browser builds of Explorer, Kanban, Workbook, Clock and the terminal view. `live.js`
  loads each one in a frame when its tab opens.
- `modules/`: overview and web build instructions for the package catalog.
- `assets/`: brand images and editorial fonts with their licenses.
- `design/`: sources that are not site content, such as the mascot recolor
  prompt and the sample files the live Explorer and Kanban start with.
  Wrangler `pages deploy` has no ignore list, so deploy from a staging copy
  that includes only public files, excluding `.git/`, `design/` and this README.

`_redirects` maps earlier `/apps/` links to each app’s canonical page.

## Live apps

Rebuild from this repository after an app or module changes. Use the Ziran SDK at `../../ziran/ziran` with its pinned npm dependencies installed.
Set `EMCC` to the Emscripten compiler.

```sh
ZIRAN_WEB_ASSETS="$PWD/design/explorer-sample" ../../ziran/ziran/ziran build \
    ../explorer/explorer.tsx --target web -o "$PWD/live/explorer/index"
ZIRAN_WEB_ASSETS="$PWD/design/kanban-sample" ../../ziran/ziran/ziran build \
    ../kanban/kanban.tsx --target web -o "$PWD/live/kanban/index"
sh ../workbook/build-web.sh
# The workbook build produces its release files in ../workbook/build/web/.
../../ziran/ziran/ziran build ../clock/src/app.tsx --target web -o "$PWD/live/clock/index"
../../ziran/ziran/ziran build ../../ziran/ziran/examples/frameworks/xterm.tsx --target web -o "$PWD/live/terminal/index"
```

After any live app rebuild, run `node design/live.mjs` from the
website root. It restores the loading bar, integrity and cache version for each
live build. It also regenerates the sitemap, titles, canonical URLs, social
metadata and structured data for all six apps, the homepage and build guide.
Keep the metadata markers in the three hand-written pages.

`node design/previews.mjs` renders the 1200 × 630 cards from
`design/preview.html` with headless Chromium. Set `CHROMIUM` for a nonstandard
binary path. Workbook uses its own illustration in `live/workbook/preview.jpg`.

Build against ZX01 packages. For a local SDK build, link each package in
`ziran.lock` to its source under `modules/` before running the commands above.
Explorer and Kanban need the current `mui` and `theme` sources for the browser
palette and iframe appearance. Kanban uses `process` and `kanban` for local files.

Workbook uses the web provider in `modules/gnumeric` and the Workbook C
calculation engine. Set `WORKBOOK_ENGINE_DIR` to its source directory when
it is outside the default build location in `../workbook/build-web.sh`.
The live sheet saves in browser storage. Its File menu imports documents and
exports a Gnumeric file or a CSV of the first sheet.

## Checks

- `SITE_ORIGIN=https://kryonlabs.com python3 ../../ziran/ziran/website/scripts/site_links.py .`
- `node design/check.mjs` runs the SDK’s `build/ziran-compile inspect --graph` on
  each live image and checks each live page against its build. It then opens the homepage, guide and Modules at
  320, 390 and 1440 pixels and each live app at 390 and 1440 pixels in headless Chromium, with
  requests limited to this folder. On the homepage it opens every app tab. Set `CHROMIUM` for a
  nonstandard binary path.
