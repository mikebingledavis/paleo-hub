# Rockies Paleo Hub

Project folder for the Rockies Paleo Hub site: fossil digs you can join, collecting rules, fossil formations, sites and museums, and ways to get involved, for the Rocky Mountains, Great Plains and beyond. Sister site to the Wyoming Geology Hub (events, shows, societies) and the Wyoming Cyber Hub. It deliberately leaves events and rock clubs to the Geology Hub.

- **Built:** 2026-11-25; dig and site details checked against organizers' websites that day.
- **Open locally:** run `py -m http.server 8765` in this folder and open http://localhost:8765 (the pages load `data.js`).

## Files

| File | What it is |
|---|---|
| `index.html` | Home: quick answers, formation slides, section doors, sister-site links |
| `digs.html` | Research digs and pay-to-dig quarries, filterable |
| `sites.html` | Fossil parks, monuments and museums, filterable |
| `formations.html` | Geologic column of the region's fossil formations |
| `rules.html` | "Can I keep this fossil?" guide and rules-by-land table |
| `involved.html` | Clubs, volunteering, online tools, where to study |
| `data.js` | Digs and sites data. Edit this to add or change entries |
| `site.css` | Shared styles |

## Yearly upkeep

Dig prices, dates and seasons change every year. Each spring, recheck the `cost`, `season` and `status` fields in `data.js`.
