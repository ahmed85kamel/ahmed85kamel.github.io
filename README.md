# Ahmed M. Kamel — Portfolio

Interactive Data Analyst portfolio website (English), exported as a single
self-contained `index.html`. The profile photo is embedded in the HTML as a
base64 data URI, so the whole site is one UTF-8 text file — no separate
image assets to upload.

Live URL after publishing: https://ahmed85kamel.github.io/

## Publish on GitHub Pages

1. Create a new **empty public** repository named exactly
   `ahmed85kamel.github.io` (no README, no .gitignore, no license):
   https://github.com/new
2. Select that repository in the Muse GitHub App so Muse can upload:
   https://github.com/apps/meta-muse-ai/installations/new
   (Choose "Only select repositories" and tick `ahmed85kamel.github.io`.)
3. Tell Muse "تم" — Muse uploads `index.html` (and this README) and
   verifies the site.
4. GitHub Pages serves a repo named `<username>.github.io` automatically
   from the default branch root. If it does not go live within a few
   minutes, open repo **Settings → Pages** and set Source to
   "Deploy from a branch", branch `main`, folder `/ (root)`.

## Edit later

Everything is in `index.html` (HTML + CSS + JavaScript in one file).
Edit text directly in the file — from GitHub's web editor or VS Code —
commit, and the site updates automatically. Project cards, filters, and
the dark-mode toggle are plain HTML/JS in the same file.

## Notes

- Fonts load from Google Fonts; everything else is self-contained.
- Synthetic-data case studies are labelled on their project cards.
