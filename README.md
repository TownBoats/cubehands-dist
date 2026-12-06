# cubehands-dist

Built static files for [cubehands.com](https://cubehands.com) — the same minified JS, CSS and prerendered HTML the site already serves publicly. Source lives elsewhere; this repo only exists so the files can be served through jsDelivr.

- `app.js` — client bundle (ES module; three.js and React load from jsDelivr)
- `style.css` — site stylesheet
- `partials/` — prerendered page HTML, split into pieces
