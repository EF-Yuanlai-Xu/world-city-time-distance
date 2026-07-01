# World Tier 1 Cities — Time & Distance

A self-contained, zero-dependency HTML tool that shows the **current time
difference** and the **great-circle distance** between any two global
**Tier 1 ("alpha") world cities**, chosen from two dropdowns.

👉 **Just open [`index.html`](index.html)** in any browser — no server, no build
step, no install. It works fully offline off `file://`.

## Features

- **40 global alpha cities** (London, New York, Tokyo, Shanghai, Singapore,
  Dubai, Sydney, São Paulo, …), each with an IANA time zone and city-center
  coordinates.
- **Time difference** computed from IANA time zones via the browser's built-in
  `Intl.DateTimeFormat`, so it is **DST-aware** — no hard-coded offsets that go
  stale twice a year. Same-zone pairs (e.g. Beijing/Shanghai, San
  Francisco/Los Angeles, New York/Washington DC) correctly report a 0 h
  difference but their real distance.
- **Distance** via the haversine great-circle formula, shown in both **km and
  miles**.
- **Live local clocks** for both cities (weekday/date + UTC offset).
- **⇄ swap** button and a responsive layout (stacks on mobile).

## How it works

Everything lives in the single `index.html`:

- Cities are a plain array of `{ name, country, tz, lat, lon }`.
- Time-zone offsets come from `Intl.DateTimeFormat(..., { timeZone })`, which
  reads the system tz database (DST included) — so offsets are always current.
- Distance uses the haversine formula on the city-center latitude/longitude.

## Customizing the city list

"Tier 1" here means the global GaWC **"alpha city"** sense. To use a different
list (e.g. the Chinese 一线城市 set, or your own cities), edit the `CITIES`
array near the top of the `<script>` block in `index.html` — each entry needs a
name, country, IANA `tz`, and `lat`/`lon`.

## License

MIT
