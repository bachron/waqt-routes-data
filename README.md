# Waqt route data

Recent real flight routes, one file per airline, updated daily: every Singapore Airlines and Scoot
flight, and other airlines' flights between Singapore and Europe.

- `index.json`: when it was updated and which airlines are listed.
- `routes/<airline code>.json`: for each flight number and pair of airports, the latest complete flight, as
  points of `[minutes after takeoff, latitude, longitude, altitude in feet]`.

## Source and licence
Built from [adsb.lol](https://adsb.lol) global history data. This database is made available under
the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Not for navigation. A route shown here is what a flight flew before, not what it will fly.
