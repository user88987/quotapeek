# QuotaPeek website

The public website for QuotaPeek, the Mac menu-bar and iPhone app that shows how much of your Claude Code, Codex and
Grok limits and API balances you have left.

Live at **https://user88987.github.io/quotapeek/** (GitHub Pages, published from `main`). App Store:
https://apps.apple.com/app/id6825354929. The app itself is in the private repo `user88987/quotapeek-app`.

**This repo is the website's only source** (since 20 Dec 2026; the app repo's old `site/` copy and its publish script
are removed in quotapeek-app#29). Edit the pages here.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home: what QuotaPeek does, features, pricing (Free, Premium $6.99 once, 14-day trial), FAQ |
| `support.html` | Help: connecting plans, API keys, the trial and Premium, widgets, contact |
| `privacy.html` | Privacy policy (QuotaPeek collects no data). Linked from App Store Connect, so keep its address |
| `style.css` | Shared styles for all three pages |
| `icon.png`, `og.png` | App icon and the 1200x630 link-preview image |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

Plain HTML and CSS: no build step, no scripts, no dependencies.

## Making a change

1. Edit the files on a branch and open a pull request. **Merging to `main` publishes the site** within a minute or
   two.
2. Preview locally with any static server, for example `python3 -m http.server 8000`, then open
   http://localhost:8000.
3. Keep the prices, trial length and feature names the same as the app and its App Store listing. The privacy and
   support addresses are entered in App Store Connect, so don't rename or move those files.
4. When the privacy policy's text changes, update its "Effective" date in `privacy.html` by hand (the old publish
   script used to do this, and also re-dated it when only another page changed).

Questions from users arrive as GitHub issues on this repo (linked from the support and privacy pages).
