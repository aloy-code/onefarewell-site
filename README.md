# ONEFarewell Funeral Services - sample website

A static website (no build step). All prices and package details are sample content for design review.

## Files
- `index.html` - the whole site (HTML, CSS and a small script for the package tabs)
- `assets/logo.png` - the bilingual logo taken from the brand handover
- `assets/favicon.png` - the emblem, cropped from the logo, for the browser tab

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `onefarewell-site`).
2. Upload these files, keeping the `assets` folder next to `index.html`, so `index.html` is at the top level.
3. In the repository, open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, then Save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

Notes
- The page asks search engines not to index it (`noindex`), because it contains sample prices. Remove that line in `index.html` when the real content goes live.
- GitHub Pages on a free account needs a public repository. A private repository needs a paid GitHub plan.
- Fonts load from Google Fonts, so the page needs an internet connection to show Montserrat.
