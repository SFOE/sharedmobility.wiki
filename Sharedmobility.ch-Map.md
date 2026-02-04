This page documents the vehicle type icon mapping used on the sharedmobility.ch map (powered by map.geo.admin.ch).

## Overview

The sharedmobility.ch API provides GeoJSON data with a `symbol` property that maps to vehicle type icons. The actual icon images are hosted on `data.geo.admin.ch` and rendered on the map based on zoom level.

## Data Flow

1. **Backend-gbfs API** (`api.sharedmobility.ch/swisstopo`) provides GeoJSON with `symbol` property
2. **geo.admin.ch** loads vector style configuration from `/rest/services/api/MapServer/ch.bfe.shared-mobility/vectorStyle`
3. **Frontend** maps `symbol` value to icon URL based on current zoom level
4. **Icons** are loaded from `https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/`

## GBFS to Symbol Mapping

The Backend-gbfs API maps GBFS `form_factor` and `propulsion_type` to internal vehicle types:

| GBFS form_factor | GBFS propulsion_type | Symbol | Description |
|------------------|---------------------|--------|-------------|
| `bicycle` | `human` | `Bike` | Regular bicycle |
| `bicycle` | `electric` / `electric_assist` | `E-Bike` | Electric bicycle |
| `cargo_bicycle` | `human` | `CargoBike` | Cargo bicycle |
| `cargo_bicycle` | `electric` / `electric_assist` | `E-CargoBike` | Electric cargo bicycle |
| `scooter` | `human` | `Scooter` | Kick scooter |
| `scooter` | `electric` | `E-Scooter` | Electric scooter |
| `moped` | `combustion` | `Moped` | Combustion moped |
| `moped` | `electric` | `E-Moped` | Electric moped |
| `car` | `combustion` / `hybrid` | `Car` | Combustion car |
| `car` | `electric` / `electric_assist` | `E-Car` | Electric car |
| `other` | `human` | `Other` | Other vehicle type |
| `other` | `electric` | `E-Other` | Electric other vehicle type |

**Note:** The system also supports `Taxi` and `E-Taxi` symbols, though these are not commonly used by current providers.

## Availability States

Each vehicle type has two states:
- **Without "0" suffix**: Vehicles available (e.g., `E-Bike`)
- **With "0" suffix**: No vehicles available (e.g., `E-Bike0`)

Example:
- Station with 5 e-bikes → symbol: `"E-Bike"`
- Station with 0 e-bikes → symbol: `"E-Bike0"`

## Icon Sizes and Zoom Levels

Each symbol has 3 icon sizes for different zoom levels:

| Icon Size | Resolution Range | Use Case |
|-----------|------------------|----------|
| **50px** | 0 - 20 | High zoom level (close view, most detail) |
| **40px** | 20 - 250 | Medium zoom level |
| **30px** | 250+ | Low zoom level (far view, overview) |

## Complete Icon Reference

### Available Vehicle Type Icons

| Vehicle Type | Symbol | Icon URLs |
|--------------|--------|-----------|
| **Bike** | `Bike` / `Bike0` | ![Bike](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Bike_50px.png) ![Bike0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Bike0_50px.png) |
| **E-Bike** | `E-Bike` / `E-Bike0` | ![E-Bike](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Bike_50px.png) ![E-Bike0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Bike0_50px.png) |
| **CargoBike** | `CargoBike` / `CargoBike0` | ![CargoBike](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/CargoBike_50px.png) ![CargoBike0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/CargoBike0_50px.png) |
| **E-CargoBike** | `E-CargoBike` / `E-CargoBike0` | ![E-CargoBike](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-CargoBike_50px.png) ![E-CargoBike0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-CargoBike0_50px.png) |
| **Scooter** | `Scooter` / `Scooter0` | ![Scooter](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Scooter_50px.png) ![Scooter0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Scooter0_50px.png) |
| **E-Scooter** | `E-Scooter` / `E-Scooter0` | ![E-Scooter](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Scooter_50px.png) ![E-Scooter0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Scooter0_50px.png) |
| **Moped** | `Moped` / `Moped0` | ![Moped](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Moped_50px.png) ![Moped0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Moped0_50px.png) |
| **E-Moped** | `E-Moped` / `E-Moped0` | ![E-Moped](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Moped_50px.png) ![E-Moped0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Moped0_50px.png) |
| **Car** | `Car` / `Car0` | ![Car](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Car_50px.png) ![Car0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Car0_50px.png) |
| **E-Car** | `E-Car` / `E-Car0` | ![E-Car](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Car_50px.png) ![E-Car0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Car0_50px.png) |
| **Taxi** | `Taxi` / `Taxi0` | ![Taxi](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Taxi_50px.png) ![Taxi0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Taxi0_50px.png) |
| **E-Taxi** | `E-Taxi` / `E-Taxi0` | ![E-Taxi](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Taxi_50px.png) ![E-Taxi0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Taxi0_50px.png) |
| **Other** | `Other` / `Other0` | ![Other](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Other_50px.png) ![Other0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/Other0_50px.png) |
| **E-Other** | `E-Other` / `E-Other0` | ![E-Other](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Other_50px.png) ![E-Other0](https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Other0_50px.png) |

**Note:** Icons shown above are 50px versions. Each vehicle type also has 40px and 30px versions for different zoom levels.

### Icon URL Pattern

All icons follow this URL pattern:

```
https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/{Symbol}_{Size}.png
```

**Examples:**
- `https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Bike_50px.png`
- `https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Bike_40px.png`
- `https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Bike_30px.png`
- `https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/E-Bike0_50px.png`

## GeoJSON Example

Example GeoJSON feature from `api.sharedmobility.ch/swisstopo`:

```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [7.4474, 46.9479]
  },
  "properties": {
    "symbol": "E-Bike",
    "provider_id": "publibike",
    "name": "Bern Bahnhof",
    "count": 12,
    "address": "Bahnhofplatz, Bern"
  }
}
```

## Multi-Vehicle Type Stations

For stations with multiple vehicle types, the Backend-gbfs API selects the symbol based on enum priority (highest priority wins):

**VehicleType Priority (lowest to highest):**

| Priority | VehicleType | Notes |
|----------|-------------|-------|
| 1 (lowest) | `OTHER` | |
| 2 | `SCOOTER` | |
| 3 | `ESCOOTER` | |
| 4 | `BIKE` | |
| 5 | `EBIKE` | **← Highest priority** (wins over all others) |
| 6 | `CARGOBIKE` | |
| 7 | `ECARGOBIKE` | |
| 8 | `MOPED` | |
| 9 | `EMOPED` | |
| 10 | `CAR` | |
| 11 (highest) | `ECAR` | |

**Example:**
- Station has: 5 E-Scooters + 0 E-Bikes
- Symbol selected: `E-Bike` (because `EBIKE` enum has higher priority than `ESCOOTER`)
- **Issue:** This causes incorrect categorization (see [Issue #30](https://github.com/SFOE/sharedmobility/issues/30))

**Correct behavior should filter by count > 0 before selecting priority.**

## Technical References

- **Vector Style Config:** `https://api3.geo.admin.ch/rest/services/api/MapServer/ch.bfe.shared-mobility/vectorStyle`
- **GeoJSON Data:** `https://api.sharedmobility.ch/swisstopo?lang=de`
- **Icon Base URL:** `https://data.geo.admin.ch/ch.bfe.shared-mobility/icons/`
- **Backend-gbfs Repository:** [Backend-gbfs](https://github.com/SFOE/sharedmobility) (private)
- **geo.admin.ch Backend:** [mf-chsdi3](https://github.com/geoadmin/mf-chsdi3) (vector style definitions)

## Related Issues

- [Issue #29: MyBuxi displayed as carsharing instead of on-demand transit](https://github.com/SFOE/sharedmobility/issues/29)
- [Issue #30: Voi stations incorrectly categorized as E-Bike stations](https://github.com/SFOE/sharedmobility/issues/30)