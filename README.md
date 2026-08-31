# ReaderMind — Website

The ReaderMind marketing site: a homepage (app info, features, design mockups, Google Play
download) and a privacy policy page. Plain HTML/CSS/JS — no framework, no build step — with
a light/dark theme toggle that's consistent across both pages.

## Files

```text
readermind-privacy/
├── index.html            (homepage)
├── privacy-policy.html
├── css/
│   ├── style.css          (shared: variables, header, footer, theme toggle, buttons)
│   └── home.css            (homepage-only: hero, phone mockups, features, download band)
├── js/main.js
└── README.md
```

## Open it

```bash
cd readermind-privacy
python3 -m http.server 8000
```

Visit `http://localhost:8000/index.html`.

## Before publishing

- **`[PLAY_STORE_LINK]`** — appears twice in `index.html` (hero button and the download
  band at the bottom). Replace both with your real Google Play listing URL.
- **Phone mockups are CSS-built placeholders**, not real screenshots — they show the
  general shape of a reading screen, library, and highlights list so the page doesn't look
  empty. Swap the `.phone-screen` contents for actual `<img>` screenshots once you have
  them (see the `<!-- This is a CSS-built mockup... -->` comment in `index.html`).
- Privacy policy placeholders (`[Insert Date]`, `[Insert Contact Email]`, etc.) — see the
  bottom of `privacy-policy.html`, or the notes below.

## Placeholders (privacy policy)

- `[Insert Date]` — last updated date
- `[Insert Your Name/Company Name]`
- `[Insert Contact Email]`
- `[Insert Website/Support Link (Optional)]`

## Notes

- Theme preference is stored in `localStorage` and applied before the page paints, so
  there's no flash of the wrong theme on reload — this works the same way on both pages.
- The thin bar at the very top of every page fills as you scroll — a small nod to
  ReaderMind's own reading-progress feature.
- The homepage only links to a Google Play button per the current request. If ReaderMind
  later ships on iOS, duplicate the `.store-btn` markup and swap in an App Store badge.

