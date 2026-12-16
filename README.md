# birdokulo – website

One static page for **birdokulo**: no build step, no framework, no external resources, no cookies, no tracking.
A [falkOSS](https://falkoss.org) project.

| Path | What |
|---|---|
| `index.html`, `style.css`, `404.html` | the page (English) |
| `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest`, `social.png` | head icons – **generated** by `brand/generate.py` in `birdokulo/birdokulo` (`brand/web/`), copied here |
| `assets/` | lockup and mark (from `brand/svg/`) |

Imprint and privacy policy are falkoss.org's – same operator, one place to keep them current.

Preview locally:

```sh
python3 -m http.server 8095
```

## Publishing

GitHub Pages via `.github/workflows/pages.yml` on every push to `main`. One-time setup: Repo → Settings → Pages →
Source: **GitHub Actions**.

Domain: **birdokulo.org** (custom domain in the Pages settings, HTTPS enforced; `www` redirects). `index.html`
carries `canonical`, `og:url` and an absolute `og:image`, `.well-known/security.txt` its `Canonical:`.

## Licence

The site's code is **AGPL-3.0-or-later** (`LICENSE`); the brand's artwork (favicons, icons, `assets/`) is copied from
`birdokulo/brand` under CC BY-ND 4.0, and the brand itself (name, logo, marks) is not covered by any licence.
