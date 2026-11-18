# Pollinate

Static marketing site for Pollinate. No build step: open `index.html` or serve the folder.

## Files

- `index.html` — markup
- `styles.css` — all styles
- `main.js` — hero zoom, dandelion, bees, reveals, dialogs, Let's talk form
- `assets/` — images and GIFs used by the page (nothing else)

Fonts load from Google Fonts. The hero video streams from Pexels.

## Run locally

```
npx serve .
```

or `python3 -m http.server`, then open http://localhost:3000 (or :8000).

## Deploy (GitHub Pages)

1. Push this folder as the repo root.
2. Settings → Pages → Source: `main` branch, `/ (root)`.

## Open items

- Case study and origin story pop-ups contain placeholder copy.
- Let's talk form opens the visitor's email client; connect a form backend if needed.
- Hero video is hot-linked from Pexels; download and host in `assets/` for production.
