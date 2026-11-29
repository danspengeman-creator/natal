# Spengeman Natal Charts

Static natal and synastry astrology chart pages for the family (Dan, Michelle, Lillian, Nolan, Maybelle), including pairwise synastry readings between family members.

## File structure

- `index.html` — landing page
- `dan.html`, `lillian.html`, `nolan.html`, `maybelle.html`, `michelle.html` — individual natal charts
- `*-synastry.html` — pairwise synastry readings (e.g. `dan-lillian-synastry.html`)
- `astronomy.min.js`, `transits.js` — chart calculation logic
- `changelog.html` — changes over time
- No build step, no server required; all CSS/JS is inlined or bundled per page

## Hosting on GitHub Pages

Already hosted at `https://danspengeman-creator.github.io/natal/`. To redeploy after changes, just commit and push to `main`.

## Updating a chart

Open the relevant `.html` file directly, all content is plain HTML/JS, edit in place and push.
