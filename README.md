# HasiPortfolio

Personal portfolio of Hasindu Vithanage, live at https://www.hasindu.dedyn.io/.

A static site with no build step: `index.html`, `assets/styles.css` and `assets/main.js`.

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

The site is served by GitHub Pages from the `main` branch (custom domain in `CNAME`).
Every push or merge to `main` redeploys it automatically, usually within a minute or two.
