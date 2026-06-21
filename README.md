# Lucille's — Diner Website

A production-grade, single-page marketing site for **Lucille's**, a family-owned American diner in
Maadi, Cairo (since 1995). Retro-diner look, warm palette, fully responsive, no build step.

## View it

**Easiest:** double-click `index.html` to open in any browser.

**With a local server** (needed only if a browser blocks the map iframe on `file://`):

```powershell
# from this folder
powershell -ExecutionPolicy Bypass -File serve.ps1 -Port 5577
# then open http://localhost:5577/
```

`serve.ps1` is a tiny static file server (PowerShell, no dependencies). Stop it with `Ctrl+C`.

## Structure

```
lucilles/
├── index.html          # all sections (nav, hero, story, signature, menu, reviews, visit, CTA, footer)
├── css/styles.css      # design tokens + layout + components
├── js/main.js          # mobile nav, menu tabs, scroll reveal, active-link, footer year
├── assets/img/         # AI-generated food & interior photos
└── serve.ps1           # optional local static server
```

## Design

- **Type:** Bebas Neue (signage headlines) · Pacifico (script wordmark) · DM Sans (body) — Google Fonts.
- **Palette:** cream paper, diner red, mustard amber, classic teal, charcoal ink (no pure black).
- **Standards:** mobile-first (375 / 768 / 1024 / 1440), 44px+ touch targets, visible focus rings,
  `prefers-reduced-motion` respected, inline SVG icons (no emoji), semantic HTML + skip link.

## Editing content

- **Text / menu items / hours / address:** all in `index.html` — search for the section comment
  (e.g. `<!-- ============ MENU ============ -->`).
- **Phone / WhatsApp:** number is `+201092915000`. Update every `tel:+201092915000` and
  `wa.me/201092915000` link if it changes.
- **Map:** the `<iframe>` and "Open in Google Maps" link in the **Visit** section.
- **Images:** drop replacements into `assets/img/` using the same filenames
  (`hero-burger.jpg`, `interior.jpg`, `burger-feature.jpg`, `breakfast.jpg`), or update the
  `<img src>` paths. Current photos are AI-generated placeholders — swap in real photography of the
  restaurant and dishes when available. For best performance, export as optimized WebP.

## Notes

- No backend: reservations/orders go through phone + WhatsApp deep links.
- All review quotes are paraphrased/representative — replace with real attributed Google reviews
  before launch if you want verbatim testimonials.
- "Best burgers" / award claims come from the provided brief; confirm wording with the owner.
