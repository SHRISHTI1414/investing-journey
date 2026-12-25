# Investing Journey

**Automating my investing journey for Lightspeed India** — a concept by Shrishti Yadav.
Not an official Lightspeed product.

An internal-tool demo for a venture investing team: it tracks Indian AI startups that raised in 2026 (outside Lightspeed's portfolio), maps them by city, profiles the founders and writes a one-page memo for each, so the team can vote on who is worth a call.

## What's inside
- **India map** with a glowing dot per city, sized by the number of rounds; tap a city to filter.
- **Workflow rail**: collect signals → profile founders → write the memo → team votes → score thesis fit → Monday digest.
- **Summary**: startups tracked, capital raised, top cities and categories, "worth a call this week".
- **Board**: filters (search, city, category, stage) and startup cards with website, one-liner, founders and verdict.
- **Founders & memo** drawer: founder backgrounds, traction and backers, risks, first-call questions and sources.
- **Guided tour** for first-time visitors, and an original ambient soundtrack generated live with the Web Audio API.

## Run it
It is a single static file. Open `index.html` in a browser, or deploy the folder to Vercel / Netlify / GitHub Pages as-is (no build step).

## Data and credits
- Funding rounds: Analytics India Magazine's tracker of 2026 Indian AI venture rounds (to 4 December 2026). Companies publicly reported as Lightspeed-backed are excluded.
- Founder profiles: compiled from public reporting; sources are linked inside each memo.
- Map: [svg-maps/india](https://github.com/VictorCazanave/svg-maps), CC BY 4.0.
