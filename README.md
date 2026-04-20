# Dott.ssa Maria Zoffoli — Static Website

Plain static site (HTML + CSS + images). No build step, no framework.

## Structure

```
.
├── index.html                   # Homepage
├── a-chi-mi-rivolgo.html        # "A chi mi rivolgo"
├── come-lavoro.html             # "Come lavoro"
├── esperienze-competenze.html   # "Esperienze e competenze"
├── percorso-formativo.html      # "Percorso formativo"
├── demo.html                    # Standalone design demo (not linked from nav)
├── styles.css                   # Shared styles (nav, footer, typography, shared components)
├── images/                      # All images (hero WebPs, expert photos, gallery)
├── .gitignore
└── README.md
```

Each page has a `<link rel="stylesheet" href="styles.css">` for the shared styles, plus a small inline `<style>` block for page-specific rules. `demo.html` is self-contained and does not use `styles.css`.

## Run locally

Any static server works. Two easy options:

```bash
# Python 3 (pre-installed on macOS)
python3 -m http.server 3000

# Node http-server
npx http-server -p 3000
```

Then open http://localhost:3000/

> Do not open `index.html` via `file://` — the page uses absolute paths (`/images/...`, `/styles.css`) that only resolve when served from the root.

## Deploy

### Vercel (recommended)

1. Push the folder to a GitHub repo.
2. In Vercel: **Add New → Project → Import** the repo.
3. Framework preset: **Other** (no build step). Output directory: root.
4. Deploy. No environment variables needed.

Vercel auto-detects static sites and serves them with global CDN + HTTPS out of the box.

### Any other static host

Upload the entire folder to Netlify, Cloudflare Pages, GitHub Pages, S3 + CloudFront, etc. No build command. Set the publish directory to the project root.

## Notes

- **WebP hero images**: `background-hero.webp` and `hero-photo.webp` are used for the homepage hero. If you ever need broader legacy support (IE11, very old Safari), you'd need PNG fallbacks via `<picture>`. Modern browsers (2020+) handle WebP natively.
- **Fonts**: IBM Plex Sans and IBM Plex Serif are loaded from Google Fonts via `<link>` tags in each page `<head>`.
