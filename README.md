# ReaderMind — Privacy Policy Page

A standalone privacy policy page for the ReaderMind app, with a light/dark theme toggle
(auto-detects system preference, remembers your choice). Built with plain HTML/CSS/JS —
no framework, no build step.

## Files

```text
readermind-privacy/
├── privacy-policy.html
├── css/style.css
├── js/main.js
└── README.md
```

## Open it

Just open `privacy-policy.html` in a browser, or serve the folder locally:

```bash
cd readermind-privacy
python3 -m http.server 8000
```

Visit `http://localhost:8000/privacy-policy.html`.

## Placeholders to fill in before publishing

Search the file for square brackets:

- `[Insert Date]` — last updated date
- `[Insert Your Name/Company Name]`
- `[Insert Contact Email]`
- `[Insert Website/Support Link (Optional)]`

## When the rest of the site is ready

The header's "Back to Home" link currently points to `index.html`, which doesn't exist
yet — update it once your homepage is built, and drop this file into the same root folder
as your other pages so the theme/fonts stay consistent.

## Notes

- Theme preference is stored in `localStorage` and applied before the page paints, so
  there's no flash of the wrong theme on reload.
- The thin bar at the very top of the page fills as you scroll — a small nod to
  ReaderMind's own reading-progress feature.
- Fully responsive: the sidebar table of contents collapses into a tap-to-expand
  accordion on narrower screens.
