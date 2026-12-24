# synaptix-market-outlook

Data file for the Synaptix **Market Outlook** research page.

- `outlook.json` is rewritten twice a day (about 5:47 AM and 5:47 PM Dubai time) by the research run.
- The website reads it from: `https://raw.githubusercontent.com/synaptixglobal/synaptix-market-outlook/main/outlook.json`
- Research and education only. Nothing here is investment advice or a recommendation to buy or sell anything.

Please do not edit `outlook.json` by hand: the next run overwrites it.

## Research fingerprints

`research-fingerprints.json` lists a fingerprint (SHA-256 code) for each Research & Analysis forecast, saved when the forecast is locked. The forecasts themselves are private to clients and are never stored here. Anyone holding a forecast can recompute its code and compare it with this file; the GitHub history shows when each code was saved. Please do not edit it by hand.
