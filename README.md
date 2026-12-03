# Memory

A condensed display sans by Bryan Aquino, inspired by the construction of dual-connector USB flash drives.

This repository holds the one-page specimen website for the typeface.

## Files

- `index.html` — the full website. The font and drawings are embedded, so this file works on its own: open it in a browser or host it anywhere (e.g. GitHub Pages).
- `fonts/Memory.otf` — the typeface.
- `assets/svg/` — the source drawings used on the page (USB line drawings, big-letter composition, labels).

## Site features

- Sticky navigation that scrolls to each section
- Hero and Details letters that switch case on hover
- Type tester with ABC / 123 / Random presets and a size slider
- Glyph browser: hover to preview, click to lock, size slider, scrolling glyph list
- Download button and email sign-up

The email form only validates and shows a thank-you message. To collect addresses, set `SIGNUP_ENDPOINT` in `index.html` to your mailing-list service's endpoint.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root.
