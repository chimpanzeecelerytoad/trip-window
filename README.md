# Trip Window

Finds the best-weather time to drive a route within the next 6 to 72 hours.

## Use it
- Quickest: unzip and double-click `index.html`. Everything works except ArcGIS sign-in and installing.
- With sign-in and install, on the laptop: in this folder run `python3 -m http.server 8123`, then open http://localhost:8123/index.html
- On a phone: the folder has to sit at an https address.

## Save to ArcGIS (once)
Open "One-time ArcGIS sign-in setup" at the bottom of the app. It shows the redirect URL to register. Needs a Creator or higher ArcGIS user type. The Client ID is kept only in this browser.

## Data
- Rain and snow amount: the ArcGIS layer "National Weather Service Precipitation Forecast", 6-hour steps
- Hourly weather type, chance of rain, wind gusts, visibility, snow, ice, temperature, alerts: api.weather.gov
- Route: the public OSRM router (its drive times run slow; type your own)
- Address search: ArcGIS World Geocoder

## How it scores
Each check point (about every 12 miles) gets 0 to 100 for the hour you would pass it. The worst factor counts fully, the others a quarter. The trip is 60% average, 40% worst spot, and a bad worst spot caps the rating. The weights are judgment calls: edit WEATHER, HAZARDS, LEVELS and the numbers in `assess` in `index.html`.
"Icy patches possible" is inferred (below freezing within 18 hours of rain or snow), not an official forecast.

## License
MIT, see LICENSE.
