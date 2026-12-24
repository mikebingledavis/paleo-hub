# Rockies Paleo Hub

Static site at https://paleo.rockymountaingeologist.com: fossil digs to join, collecting rules, fossil formations, sites and museums, and ways to get involved. Plain HTML, CSS and JavaScript with no build step. GitHub Pages serves the `main` branch, so whatever reaches `main` is live. Work on a branch and open a pull request.
See `README.md` for what each page is for.

## Content

- Digs and sites are in `data.js`; the comment at the top explains every field. The text on the other pages is in the HTML.
- Events, shows and rock clubs belong on the Geology Hub. Don't add an events calendar here.
- Never guess a price, date, age limit or link. Take it from the organizer's own page. When something isn't posted, write "Ask the museum", as other entries do.
- `keep` tells people whether they may take fossils home. Set it only from what the organizer says; use `ask` if it isn't clear.
- `rules.html` tells people what is legal. Change it only from the law or the agency's own page (BLM, Forest Service, National Park Service, the state), never from a blog or from memory, and name the source in the pull request.
- Dig prices and seasons change every year. When you recheck `data.js`, update `checked` in it. Don't change it otherwise.
- Every photo needs its author, license and Wikimedia source in the `SLIDES` list in `index.html`.

## Shared parts

- `ticker.js` is the same file on all six hub sites. Don't change it here alone. Its headlines come from a page on the main site, so a wrong headline is fixed there.
- Outside text must go through the page's `esc()` before it reaches `innerHTML`.

## Checks

Run these from `.github/site-check` after every change. They need Node 24.8 or newer and Chrome.

- First time only: `npm ci --ignore-scripts`
- `npm run check` looks for bad HTML, script errors, missing files, broken links inside the site and bad data entries. It must pass before you finish. It also runs on every pull request.
- `npm run links` visits every outside link. "Couldn't check" often only means the site blocks robots, so open the page before calling it dead.

If a check fails, fix the page or the data. Don't loosen the check to get it to pass. When a page starts to accept a new `#word` link that its script handles, add the word to `config.json`.

To look at the site, run `python -m http.server 8765` in the main folder (`py -m http.server 8765` on Windows) and open http://localhost:8765. Look at phone width too.

## Ask first

Ask before changing `CNAME`, `.nojekyll`, the workflows, the site's colors and fonts, or adding a library. Fix what was asked and leave unrelated entries and formatting alone.

This repository is public. Keep private names, contact details, client work and keys out of files, commits and pull requests.

When you finish, list what changed, the source for each new or changed fact, and which checks you ran.
