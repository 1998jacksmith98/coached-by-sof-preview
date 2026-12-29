# Coached by Sof — preview site

Halfpenny Digital preview for **Sofia Tzourou** ([@coachedbysof](https://www.instagram.com/coachedbysof/)), trading as **Coached by Sof**.

Static site (HTML / CSS / JS). Deploy from the repo root on Vercel with zero configuration.

## Start here

Content pack (source of truth): `BRIEF.md`, `brand/`, `photos/`, `videos/`, `reviews/`.

## Run locally

```bash
npx --yes serve -l 4173 .
```

Open `http://localhost:4173`.

## Structure

- `index.html` — page
- `css/styles.css` — styles
- `js/main.js` — nav, form, FAQ, motion
- `assets/img/` — responsive WebP (+ OG / apple-touch)
- `assets/video/` — compressed training clip
- `assets/fonts/` — self-hosted Syne, Instrument Serif, Outfit (woff2)
- `photos/`, `videos/`, `brand/`, `reviews/`, `BRIEF.md` — original pack (kept)

## Notes

Preview only: enquiry form shows a client-side success state and does not send email. No privacy / terms / cookie banner.
