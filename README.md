# market-metrics
Tech Metrics for Miami Dade and Broward (index.html, ?market=Broward), read from data/market.json.
Rebuild the data with tools/build_market_json.py.
https://itg-metrics.github.io/market-metrics/

Logo: M inside an M since Dec 29, 2026. The earlier sun logo is kept in `logo/sun/`: to go back, copy `favicon.svg`, `favicon.png`, `favicon-32.png` and `apple-touch-icon.png` from there to the top folder and `market-light.svg` / `market-dark.svg` to `logo/`, then bump the `?v=` numbers (and set `MARKET_LOGO` in team-metrics `tools/mkicons.py`).

Look: `market-polish.css` (same look as the team scorecards; the only look since Dec 22, 2026), loaded after the CSS inside `index.html`. It uses the font and `ribbon.js` from team-metrics. Bump its `?v=` in `index.html` after a change.
