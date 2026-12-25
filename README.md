# Investing Journey

**Automating my investing journey for Lightspeed India** — a concept by Shrishti Yadav.
Not an official Lightspeed product.

An internal-tool demo for a venture investing team: it tracks Indian AI startups that raised in 2026 (outside Lightspeed's portfolio), maps them by city, profiles the founders and writes one-page memos, so the team can vote on who is worth a call.

**Live demo: https://investing-journey-phi.vercel.app**

![India map of 2026 AI funding rounds beside the workflow](screenshots/home.png)

## The idea
A venture team hears about new rounds from scattered news and trackers, then researches founders one by one. Investing Journey puts that on one screen and in one format:

1. **Collect signals**: funding rounds from news and trackers, mapped by city.
2. **Profile founders**: education, past companies, who backed them.
3. **Write the memo**: one format, with sources and risks.
4. **Team votes**: upvotes show where conviction builds.
5. **Score the thesis fit** (next): rank by founders, momentum and fit.
6. **Monday digest** (next): new names and movers, sent to the team.

The demo tracks 85 startups across 11 cities, with founder profiles ready for 10 of them.

![Summary and startup board](screenshots/board.png)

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
