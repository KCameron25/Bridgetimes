# Fleetwood tides and bridge

High and low tide times for Fleetwood, and when the marina bridge should be open or closed to people crossing. Search by date or month, 2020 to 2045.

Live site: https://kcameron25.github.io/Bridgetimes/

## How it works

- Static site with no build step: `index.html` and `tides.js`.
- The bridge is taken as closed from 2 hours before each high tide until 2 hours after.
- Tides are calculated in the browser from Heysham gauge data, adjusted for Fleetwood (high tides 4 minutes earlier; heights -0.14 m at high and +0.05 m at low).
- Checked against published Fleetwood times on nine days: high tides within 9 minutes, low tides within 13.

These are predictions, not a live feed. Not for navigation or beach safety.

## Credits

- Tidal data: [TICON-4](https://www.seanoe.org/data/00980/109129/), CC BY 4.0, modified as described above.
- Calculation: [Neaps tide predictor](https://github.com/openwatersio/neaps), MIT licence, bundled in `tides.js`. See `THIRD-PARTY.txt`.
