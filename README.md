# re7 v0.2 — Football Intelligence

## What this version does
- Arabic RTL mobile-first web app (PWA-ready).
- Fetches the Open Matchday competition index at runtime.
- Lets the user select a competition and fetch its current-season CSV results and fixtures.
- Calculates last-five-match descriptive averages for goals, corners, fouls, shots, shots on target, cards, and offsides only when those fields exist in the source.
- Shows upcoming fixtures and up to four statistical candidate summaries when enough data exists.

## Important limits
- The app fetches data when opened or when the user taps refresh. It does NOT run a background job while closed.
- The upstream dataset refreshes daily (not live/in-play).
- Detailed stats are uneven across competitions. Missing CSV cells/columns are shown as unavailable, never converted to zero.
- The daily candidates are descriptive averages, NOT calibrated probabilities, guaranteed picks, betting advice, or proven high-confidence recommendations.
- This is a static PWA starter, not yet a native App Store / Google Play release.
- The source project says its data is for informational/research/non-commercial use. Review its current license and attribution requirements before deployment or any commercial use.

## Deploy
Host this folder on an HTTPS static host. GitHub Pages can host static files free for public repositories subject to GitHub's current plan terms. Open the deployed URL in Safari > Share > Add to Home Screen.

## Data source
https://github.com/oladeeayo/open-matchday
Raw index and CSVs are fetched from raw.githubusercontent.com. The season is currently set to 2627 (2026/27); update the season selector when the source changes its published season files.

## Next engineering steps
1. Verify source terms and live CSV schema against each competition.
2. Add backtesting and calibration before displaying probability percentages.
3. Add automated scheduled snapshot/picks generation using a backend or scheduled CI workflow; this static version cannot generate while closed.
4. Consider a second source for missing offsides/player/advanced stats.
