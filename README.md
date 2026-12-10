# Manga source catalog

Static HTTPS catalog for the MangaReader Android app, published with GitHub Pages.

## Publish

1. In repository Settings → Pages, choose **GitHub Actions** as the publishing source.
2. Push updates to `site/catalog/sources.json` on `main`; the workflow deploys them automatically.
3. The JSON endpoint will be `https://kokomostafiz-creator.github.io/manga-source-catalog/catalog/sources.json`.

The catalog currently contains no source entries. Add only source definitions with compatible, authorized adapters.