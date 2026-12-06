# Logo Studio

A browser-based Logo (turtle graphics) playground: write Logo code, watch the turtle draw it live, and export to SVG/PNG. It is a fully static site with no backend.

## Features
- Logo interpreter (FD, BK, RT, LT, REPEAT, TO/END procedures, variables, IF/IFELSE, colors, pen width, TT text, ...)
- Animated drawing (Instant / Fast / Medium / Slow), turtle/car/arrow cursors
- Presets, auto-run after 5 s of idle typing, pan & zoom, SVG/PNG export
- `window.logoStudio` JavaScript API

## Local development
```bash
npm install
npm run watch:css   # rebuilds styles.css while you edit index.html
# open index.html in a browser (or: npx serve .)
```
`styles.css` is committed, so you don't need a build step to deploy. If you add new Tailwind classes, run `npm run build:css` and commit the result.

## Deploy (Cloudflare Pages)
- Framework preset: **None**
- Build command: *(empty)* (or `npm run build:css`)
- Build output directory: `/`

Every push to `main` triggers a redeploy.
