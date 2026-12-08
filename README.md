# ARXON — Cloud & DevOps Website

A responsive, single-page Cloud & DevOps agency/portfolio website built with HTML, CSS and vanilla JavaScript.

## Files
- `index.html` — page structure and content
- `style.css` — responsive styling, layout, animations and visual effects
- `script.js` — mobile navigation, reveal-on-scroll and copy-email interaction

## Run locally
From this directory, run:

```bash
python3 -m http.server 8002
```

Then open http://localhost:8002

## Customize before publishing
1. Replace `ARXON` with your preferred personal brand or company name.
2. In `index.html`, replace `hello@example.com` with your real email in both the `mailto:` link and the copy button's `data-email`.
3. Update the project descriptions and technology list to match tools you have actually used.
4. Do not claim uptime, production deployments, or client work unless you can verify them.

## Notes
- The page uses Google Fonts from an external CDN. A network connection is needed to load those fonts; system fallbacks are provided.
- No framework or build step is required.
