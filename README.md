# Radio Weather

**HF propagation at a glance, worked out for your own locator.** Radio Weather shows how 160 m to 10 m should behave today, hour by hour, from live space weather and the nearest ionosonde. It runs in any modern browser, on a PC or a phone, with nothing to install.

**Try it:** https://sparks72.github.io/HF-Band-Conditions/

## What it shows

- **Today's verdict:** Good, Fair, Poor or Storm, with a one-line summary.
- **Right now:** one bar per band. The longer the bar, the better the band this hour. The colour where a bar ends matches its verdict.
- **Today, hour by hour:** every band across the day in your local time, drawn over your own daylight, twilight and night. Tap an hour to see why each band is open or closed: above the MUF, D-layer absorption, greyline, NVIS or a disturbed field.
- **Bands today, best first:** each band's best and usable windows.
- **Space weather:** Kp for the last 24 hours and the next 48, the nearest ionosonde's foF2 and MUF(3000), solar flux and sunspots, flare blackout odds, solar wind, and where the auroral oval sits compared with you.

Choose **CW**, **SSB** or **FT8**. Weak-signal modes stretch every opening. Type your Maidenhead locator (4 or 6 characters) or press **Use my location**. The page remembers both and refreshes itself every 15 minutes.

## How it works

The hour squares come from a simple model, not a prediction service:

1. A daily foF2 curve set by the solar flux, the sun's height at your locator and the season.
2. Scaled to the nearest ionosonde when it is within 1600 km and has reported in the last 3 hours.
3. MUF from foF2. Bands from 20 m up use a slightly higher MUF for long DX hops.
4. D-layer absorption from the sun's height, hardest on the low bands.
5. Storm damage from Kp, scaled to your geomagnetic latitude. Northern stations feel a storm sooner.

The model knows nothing about the far end of a path, local noise or your antenna. Treat it as a guide.

## Data

- NOAA Space Weather Prediction Center: Kp observed and forecast, solar flux and sunspots, the 3-day forecast, solar wind.
- Ionosondes from GIRO, via prop.kc2g.com.

The footer of the page says which feeds were live at the last update.

## Receive only

Radio Weather never talks to a radio. It only reads public space weather data.

Written by Paul Harrison, DJ0CU / G4ADF.

---

## ☕ Support

If this tool has been useful to you, you're welcome to buy me a coffee: **[paypal.me/PaulHarrison810](https://paypal.me/PaulHarrison810)**

More of my free browser tools: **[sparks72.github.io](https://sparks72.github.io/)**
