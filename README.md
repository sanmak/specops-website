# specops-website

Marketing site for [SpecOps](https://github.com/sanmak/specops), served by GitHub Pages.

Live: <https://sanmak.github.io/specops-website/>

## What's here

- `index.html`: the whole page. Plain HTML, no build step.
- `assets/styles.css`: styles. Tokens are CSS variables defined at the top and documented in `DESIGN.md`.
- `assets/main.js`: theme toggle, accessible tabs, copy buttons. No dependencies.
- `assets/fonts/`: IBM Plex Sans and Mono (SIL Open Font License, see `OFL.txt`), self-hosted so the page makes no third-party requests.
- `assets/og.png`: 1200×630 social preview image.
- `404.html`: not-found page.
- `.nojekyll`: tells Pages to serve files as-is.

## Edit and preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Keeping it accurate

Every claim on the page comes from the SpecOps repo. When SpecOps changes, check these against the source:

| Page claim | Source of truth in sanmak/specops |
| --- | --- |
| Seven drift checks | `core/reconciliation.md` |
| Evaluation dimensions, `minScore` 7, `maxIterations` 2 | `core/evaluation.md`, `docs/REFERENCE.md` |
| Dependency gate criteria | `core/dependency-introduction.md` |
| Install commands | `README.md`, `QUICKSTART.md` |
| Supported platforms | `generator/generate.py` (`SUPPORTED_PLATFORMS`) |
| Spec excerpts | `.specops/drift-detection/` |

## Deploy

GitHub Pages, Settings → Pages → Deploy from a branch → `main` / `(root)`. Every push to `main` redeploys.
