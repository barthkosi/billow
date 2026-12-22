# Billow (`AGENTS.md`)

Billow is a static, zero-build-step 2D/3D banner builder. Cloudflare Workers Assets (`wrangler.jsonc`) serve the repo root as-is, and `watch.js` serves the same files locally with live reload. The homepage is `index.html` at `/`.

## Layout

- **`index.html`** — Banner builder markup, SVG artwork, editor logic, and the 3D cloth preview.
- **`style.css`** — Billow-only styles layered on the shared workbench kit.
- **`components/interface/`** — Shared Icon Factory workbench UI (`components.css`, `components.js`, `template.html`).
- **`styles/color.css`** and **`styles/typography.css`** — Semantic color tokens and the type scale imported by `components.css`.
- **`assets/`** — Shared static assets.
- **`watch.js`** — Local static server with live reload (`npm run watch` or `npm run dev`).

## Working on Billow

1. Edit `index.html` and `style.css`. Keep shared tokens, layout, and controls in `components/interface/`.
2. Link the shared UI kit with root-relative paths (`components.css` automatically imports `styles/color.css` and `styles/typography.css`):
   ```html
   <link rel="stylesheet" href="./components/interface/components.css" />
   <link rel="stylesheet" href="style.css" />
   <script src="./components/interface/components.js"></script>
   ```
3. Run `npm run watch` and open `http://localhost:5501/`.
4. Do not add a bundler or build step — files in this repo are served statically as-is.
