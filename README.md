# 🛸 Drone Steroid

**Flight time, range and camera maths before takeoff.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for drone pilots and creators who want the number now, not another account.

![Drone Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/drone-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Flight time real** (minutes)
- **Battery swaps** (batteries)
- **Storage needed** (GB)
- **Distance per battery** (km)
- **Ground sample distance** (cm/pixel)
- **Photo overlap count** (photos)
- **ND filter stops** (stops)
- **Propeller tip speed** (m/s)
- **Wind margin** (km/h)
- **Charge time total** (minutes)
- **Job price guide** (€)
- **Insurance per flight** (€/flight)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
