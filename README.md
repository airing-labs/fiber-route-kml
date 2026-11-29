# fiber-route-kml

> FTTx optical fiber route KML/KMZ generator with 1310/1550 nm optical link budget calculation.

[![CI](https://github.com/gas-gatrapurna/fiber-route-kml/actions/workflows/ci.yml/badge.svg)](https://github.com/gas-gatrapurna/fiber-route-kml/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**fiber-route-kml** takes a Google Maps directions URL, snaps waypoints to real road geometry via the Google Maps Platform Routes API, calculates 1310 nm / 1550 nm attenuation and splice budgets, and writes a non-destructive KML + KMZ overlay ready for Google Earth.

## Features

- Resolves `maps.app.goo.gl` shortlinks and full Google Maps `/dir/` URLs into waypoints
- Calls `routes.googleapis.com/directions/v2:computeRoutes` (`DRIVE` snap-to-road)
- Decodes encoded polylines into `(lat, lng)` coordinates
- Computes FTTx optical link budget (`0.35 dB/km @1310nm`, `0.20 dB/km @1550nm`, plus `0.05 dB` per 2.5 km splice closure) with `NORMAL` / `WARNING` / `CRITICAL` thresholds
- Injects `FIBER_LINE_*` (`LineString`) and `FIBER_WP_*` (`Point`) placemarks into a new KML copy (`--out`) and packages a `.kmz` archive without mutating the source file

## Installation

```bash
git clone https://github.com/gas-gatrapurna/fiber-route-kml.git
cd fiber-route-kml
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[google,dev]"
```

Offline functions (`decode_polyline`, `calculate_optical_budget`, `inject_route_to_kml`) require **zero external dependencies** (`pip install -e .`).

## Usage

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/gcp-service-account.json
fiber-route-kml \
  --url "https://maps.google.com/maps/dir/..." \
  --kml ./base-network.kml \
  --out ./base-network-routed.kml \
  --name "Backbone Sector North"
```

## Example Output (Optical Link Budget)

```text
Route      : Backbone Sector North (12.40 km, 5 splice points)
1310 nm    : 4.59 dB total loss (4.34 dB fiber + 0.25 dB splices) -> NORMAL
1550 nm    : 2.73 dB total loss (2.48 dB fiber + 0.25 dB splices) -> NORMAL
Outputs    : ./base-network-routed.kml, ./base-network-routed.kmz
```

## Development

```bash
ruff check src tests
pytest -v
```

## Related Projects (FTTH Suite)

| Repository | Description |
|---|---|
| **[G-A-S-UNIVERSE/airing-go](https://github.com/G-A-S-UNIVERSE/airing-go)** | Go-native 4-layer ISP automation engine (Zabbix · LibreNMS · Akvorado · OLT) |
| **[G-A-S-UNIVERSE/airing](https://github.com/G-A-S-UNIVERSE/airing)** | Python FastAPI OLT orchestration reference API |
| **[gas-gatrapurna/fiberdoctor](https://github.com/gas-gatrapurna/fiberdoctor)** | Zero-dependency Go FTTH OLT diagnostics & optical triage toolkit |

## License

MIT
