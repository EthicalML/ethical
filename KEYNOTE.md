# Signals keynote

`public/keynotes/signals-2026/` is the compiled, standalone Signals Berlin presentation, served at https://ethical.institute/keynotes/signals-2026/. Astro copies this directory unchanged into `dist/keynotes/signals-2026/`; the existing Pages workflow publishes it when this PR is merged to `master`. It has its own full-screen layout and does not use the Astro navigation or route transitions.

The package contains 41 speaking stops, six preloaded Three.js hardware models, local fonts, a portrait, and the closing QR code. Daytime and storm scenes use coordinated light/dark palettes. The repaired enclosure becomes a memory-rack drawer; nested mechanical sleeves open into a funnel, activity crystals assemble into eight agent cubes, and a 6,800-star field gathers into a rotating galaxy only on the final Thank You stop. The engine opens and reassembles, then separates into four retained assemblies: housing, cylinder, crankshaft and governor. No covers are ejected during that separation. All hardware floats without artificial ground-shadow planes. One first-slide JPEG is shipped for social sharing; there is no screenshot fallback. A PDF can be exported separately if needed. Click, Space, Enter, Page Down, or Right advances; P opens the presenter window. Hash links such as `/keynotes/signals-2026/#4.7` open a specific stop. Reduced-motion support remains built into the presentation.

The identity section includes an illustrative shared-admin-credential failure, followed by its safeguards. A metal robot assembles behind the credential cards, with opaque depth-tested parts and red sensor eyes. It retreats as three thick blue covers seat sequentially around the credentials. Security footnotes are white over the autumn foothills. The security divider object is enlarged, and the SRE control-loop slide places the raised engine left of the lowered text block.

## Updating the package

The editable source currently lives separately at `~/Programming/agentic/astra-keynote`; this directory is a release artifact, not its source repository. Make presentation changes there and run:

```sh
npm run build -- --base=/keynotes/signals-2026/ --outDir=tmp/keynote-package
```

Replace this repository's `public/keynotes/signals-2026/` with that output in a new website worktree. Copy the source project's current `PREFLIGHT.md` into the package, and `node_modules/three/LICENSE` as `THREE-LICENSE.txt`. Do not edit hashed bundles directly.

Keep Vite's `/keynotes/signals-2026/` base and the runtime `import.meta.env.BASE_URL` asset references: root-relative portrait, QR, or checklist paths will break on the published URL. All presentation assets are local; no server or new deployment workflow is required. Google Analytics is an optional external request on the production hostname only, excluded from localhost and presenter windows.

## Verification

Run the website's lint, ratchet and build checks. Serve the resulting `dist/` and verify `/keynotes/signals-2026/`, including all 41 stops, deep-link reloads, presenter notes at the final stop, clicker controls, and desktop/mobile layouts. The source project's `scripts/verify-clicker.mjs` accepts `KEYNOTE_URL` for checking the packaged route.

The presentation preserves a 16:9 stage on phones (letterboxed in portrait); landscape orientation is recommended for reading the detailed charts. The website's article typography and mobile layout are not applied to this standalone release.

## Sharing and analytics

The static HTML includes Open Graph and X large-image card metadata for the first-slide image at `/keynotes/signals-2026/keynote-preview-20260910.jpg` (1200 by 675). Crawlers do not need to execute JavaScript. Regenerate it from the source project's local preview using `node scripts/capture-sharing-preview.mjs`; version the image filename and metadata together when changing the picture. Cached previews on sharing platforms may need a fresh scrape.

The top-left speaker name links to `https://www.linkedin.com/in/axsaucedo/` in a new tab. The separate SIGNALS link returns to the opening slide.

GA4 reuses `G-L2HXV1W6H6` from `BaseLayout.astro`. The tag loads asynchronously after page load only on `ethical.institute`, outside presenter mode. The page URL excludes the slide fragment. Standard GA4 and shared enhanced-measurement settings apply; no custom slide events are sent. The presentation remains usable when analytics is blocked. Analytics verification uses intercepted tag requests to avoid polluting production reports.


## Enterprise AI 2026

`public/keynotes/ai-enterprise-2026/` contains the 24-stop enterprise presentation, including the final gathering galaxy and live-deck QR. Editable source is in the `enterprise-ai-2026/site/` directory of the KAOS docs repository. Build with `npm run build -- --base=/keynotes/ai-enterprise-2026/`; the production environment sets the live deck URL. The portrait enters with its slide without a second reveal reset. Sharing metadata uses the opening-slide `preview.jpg`.

The former `/keynote/` address redirects to `/keynotes/signals-2026/`. Both talks use the existing Institute analytics property, disabled on localhost and presenter views. Browser verification intercepts analytics requests.

## eTail Germany Connect 2026

`public/keynotes/etail-2026/index.html` is the opening keynote of eTail Germany Connect 2026 in Berlin (14 Oct 2026), "Winning with Agentic Commerce": 31 stops in one self-contained HTML file with no external requests. Editable source is `~/Programming/agentic/etail-conf` (private); the file is a copy of its built `unified/index.html` with the title and sharing metadata replaced, and the PaaS film removed (`const PAAS = false;` and the reel iframe's `create()` made a no-op), so `unified/reel/` is not shipped. To update, rebuild there with `make build-unified` and reapply those three edits.

## JUCC 2026

`public/keynotes/jucc-2026/index.html` is the opening talk of the workshop "Cómo regular la IA" at JUCC 2026 (Udelar, Montevideo, 11 Dec 2026), "Cómo Europa regula a la AI: de los datos a los agentes": 16 stops in Spanish, in one self-contained HTML file with no external requests. Editable source is the public repo https://github.com/axsaucedo/jucc-2026-ai-policy (`reel/`, three.js with its own engine code, MIT dependencies only; credits in its `CREDITS.md`). The file is a copy of its built `reel/dist/index.html` with the title and sharing metadata replaced; `preview.jpg` is the first stop at 1200 by 675. To update, rebuild there with `make thumbs` and reapply those two edits. Keys: Right, Space or click to advance, Left to go back, F for full screen, N for notes, P for the presenter window.
