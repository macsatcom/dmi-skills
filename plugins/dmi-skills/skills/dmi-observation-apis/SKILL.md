---
name: dmi-observation-apis
description: >
  Reference for DMI's real-time observation APIs: Meteorological Observations, Oceanographic
  Observations & Tidewater, and Lightning Data. All three follow the OGC API - Features standard
  (v2, GeoJSON) and share identical query parameter patterns with domain-specific collections,
  parameters, and response schemas.

  TRIGGER THIS SKILL WHEN:
  - Querying real-time weather observations (temperature, wind, humidity, pressure, precipitation)
  - Querying ocean observations (water temperature, sea level, waves, currents, salinity)
  - Querying tidewater predictions (high/low tide times and levels)
  - Querying lightning strike data (triangulated strikes and raw sensor data)
  - Listing active weather, ocean, or lightning stations
  - Filtering observations by station ID, parameter, time range, or bounding box
  - Using the "period" parameter for latest observations
  - Interpreting ocean QC status codes (none/auto/manual) and QC result codes (0-6)
  - Understanding lightning sensor data vs triangulated observations

  SYMPTOMS:
  - Agent uses wrong collection name (e.g. "observations" instead of "observation")
  - Agent queries station collection with period=latest (period works on observation, not station)
  - Agent tries to filter stations by parameterId (parameterId is for observations, stations use type/status)
  - Agent doesn't include &datetime when filtering stations by status=Active (gets historically active, not currently active)
  - Agent uses sortorder on station collection in MetObs/OceanObs (only lightning stations support sort)
  - Agent confuses tidewater (predictions) with observation (measurements) collections
  - Agent ignores qcStatus/qcResult fields in ocean observations
  - Agent expects stationId filter on lightning observations (lightning observations don't have stationId)
metadata:
  version: 0
---

# DMI Observation APIs (MetObs, OceanObs, Lightning)

**Core principle:** All three APIs share the OGC API - Features pattern: two primary collections (`station` and `observation`) with identical query parameter conventions. The differences are in collection names, available parameters, and response property schemas.

## Meteorological Observations API

**Swagger:** `https://opendataapi.dmi.dk/v2/metObs/swagger-ui/index.html`
**Base path:** `/v2/metObs`

### Collections

| Collection | Description |
|-----------|-------------|
| `station` | Weather stations with metadata |
| `observation` | Individual measurements from stations |

### Station Collection (`/collections/station/items`)

Query parameters: `datetime`, `stationId`, `status`, `type`, `limit`, `offset`, `bbox`, `bbox-crs`

Station types (`type` parameter):
- `Synop` -- Weather stations registering wide variety of meteorological parameters
- `GIWS` -- Road weather stations
- `Pluvio` -- Precipitation-only stations
- `Manual precipitation` -- Manual precipitation measurement stations
- `Manual snow` -- Manual snow depth measurement stations

**Key station rule:** When filtering by `status=Active`, always include a `datetime` range to get currently active stations. Without `datetime`, you get stations that have been active at *any* point in history:
```
# Currently active stations (use current date or open-ended future)
?status=Active&datetime=2024-01-01T00:00:00Z/..

# All stations that have ever been active (includes decommissioned)
?status=Active
```

Station response properties include: `name`, `owner`, `type`, `country`, `stationId`, `parameterId` (list of what the station measures), `status`, `operationFrom`, `operationTo`, `validFrom`, `validTo`, `stationHeight`, `barometerHeight`, `wmoStationId`, `wmoContryCode`, `regionId`.

### Observation Collection (`/collections/observation/items`)

Query parameters: `datetime`, `stationId`, `parameterId`, `limit`, `offset`, `bbox`, `bbox-crs`, `period`, `sortorder`

**The `period` parameter** is critical for real-time queries. It overrides any `datetime` filter:

| Value | Meaning |
|-------|---------|
| `latest` | Single most recent observation |
| `latest-10-minutes` | Observations within last 10 minutes |
| `latest-hour` | Observations within last 60 minutes |
| `latest-day` | Observations within last 24 hours |
| `latest-week` | Observations within last 7 days |
| `latest-month` | Observations within last month |

```
# Latest observation for station 06126
?period=latest&stationId=06126

# All temperature observations in last hour for Denmark area
?period=latest-hour&parameterId=temp_dry&bbox=7,54,16,58
```

**Sort order:** Use `sortorder=observed,DESC` for newest-first. Avoid sorting unless needed -- unsorted responses are faster.

Observation response properties: `parameterId`, `stationId`, `created`, `observed`, `value`.

### Key MetObs Parameters (ParameterId)

Common weather parameters:
- `temp_dry` -- Dry bulb temperature (2m)
- `temp_dew` -- Dew point temperature
- `humidity` -- Relative humidity
- `wind_speed` -- Wind speed
- `wind_dir` -- Wind direction
- `wind_gust` -- Wind gust
- `pressure_at_sea` -- Atmospheric pressure reduced to mean sea level
- `precip_past1h` -- Precipitation past 1 hour
- `precip_dur_past10min` -- Precipitation duration past 10 minutes
- `sun_dur_past10min` -- Sunshine duration past 10 minutes
- `visib_mean_last10min` -- Mean visibility last 10 minutes
- `cloud_cover` -- Cloud cover
- `snow_depth_man` -- Manual snow depth
- `temp_soil` -- Soil temperature
- `weather` -- Present weather code (SYNOP)

For the full parameter list (30+ parameters), see DMI documentation or query the collection metadata at `/v2/metObs/collections/observation`.

## Oceanographic Observations & Tidewater API

**Swagger:** `https://opendataapi.dmi.dk/v2/oceanObs/swagger-ui/index.html`
**Base path:** `/v2/oceanObs`

### Collections

| Collection | Description |
|-----------|-------------|
| `station` | Ocean measurement stations |
| `observation` | Individual ocean measurements |
| `tidewater` | Tidewater predictions (forecasted, not measured) |
| `tidewaterstation` | Tidewater prediction stations |

### Observation Collection (`/collections/observation/items`)

Same query parameters as MetObs, plus QC-specific response fields.

Key ocean parameters (`parameterId`):
- `tw` -- Water temperature
- `sealev_ln` -- Sea level (local datum)
- `wave_height` -- Wave height
- `wave_period` -- Wave period
- `wave_dir` -- Wave direction
- `current_speed` -- Current speed
- `current_dir` -- Current direction
- `salinity` -- Salinity
- `air_temp` -- Air temperature (at station)
- `wind_speed` -- Wind speed (at station)
- `wind_dir` -- Wind direction (at station)

### Quality Control (QC) in Ocean Observations

Every ocean observation includes `qcStatus` and `qcResult`:

**qcStatus values:**
| Value | Meaning |
|-------|---------|
| `none` | No Quality Control performed |
| `auto` | Automatic real-time QC performed |
| `manual` | Manual QC performed by oceanographer |

**qcResult values:**
| Value | Meaning |
|-------|---------|
| Not present | No errors found |
| `1.0` | Value check -- water level too high |
| `2.0` | Value check -- water level too low |
| `3.0` | Step check -- change too big |
| `4.0` | Step check -- value locked |
| `5.0` | Consistency check -- water temperature error |
| `6.0` | Data is erroneous |

**Always check qcStatus and qcResult before trusting ocean observations.** Data with `qcResult >= 1.0` should be treated as potentially erroneous.

### Tidewater Collection (`/collections/tidewater/items`)

Tidewater predictions are forecasted (not measured) water levels for navigation. They use a separate station set from observation stations.

Additional query parameter: `predictionType`

| Value | Meaning |
|-------|---------|
| `10minutes` | 10-minute interval predictions |
| `minimum` | Low tide predictions |
| `maximum` | High tide predictions |
| `minimum_maximum` | Both low and high tide |

```
# Tide predictions for station 20333, January 2025
?datetime=2025-01-01T00:00:00Z/2025-01-31T23:59:59Z&stationId=20333&limit=10000
```

Tidewater response properties: `created`, `predictionTime`, `predictionType`, `stationId`, `value`.

The `observation` collection uses `observed` (measurement time), while `tidewater` uses `predictionTime` (forecasted time).

### Tidewaterstation Collection (`/collections/tidewaterstation/items`)

Only `datetime`, `stationId`, `limit`, `offset`, `bbox`, `bbox-crs` query params. The `datetime` parameter is NOT used (per OpenAPI spec -- added for OGC compliance only).

Response includes `lowAstronomicalTide` and `meanLowWaterSpring` reference levels.

### Station Types (Ocean)

- `Tide-gauge-primary` -- Primary sea level measurement stations
- `Tide-gauge-secondary` -- Secondary sea level stations
- `Wave-buoy` -- Wave measurement buoys

## Lightning Data API

**Swagger:** `https://opendataapi.dmi.dk/v2/lightningdata/swagger-ui/index.html`
**Base path:** `/v2/lightningdata`

### Collections

| Collection | Description |
|-----------|-------------|
| `station` | Lightning sensor stations |
| `observation` | Triangulated lightning strike positions |
| `sensordata` | Raw data from individual lightning sensors |

### Observation Collection (Triangulated Lightning)

This is **triangulated** lightning data -- computed positions from multiple sensor readings.

Query parameters: `datetime`, `type`, `limit`, `offset`, `bbox`, `bbox-crs`, `period`, `sortorder`

**Lightning type values** (use numeric value):
| Type | Value | Meaning |
|------|-------|---------|
| 0 | Cloud-to-ground (CG) | Lightning strike to ground |
| 1 | Cloud-to-cloud (CC) | Intra-cloud or inter-cloud discharge |

Observation response properties:
- `amp` (float, kiloamperes) -- Stroke strength
- `strokes` (integer) -- Number of strokes in the flash
- `type` (float) -- Lightning type (0 or 1)
- `sensors` (string) -- Comma-separated sensor IDs that detected this strike (DMI-owned sensors only)
- `created`, `observed` -- Timestamps

**Important:** The `sensors` field only lists DMI-owned sensors. Third-party sensors used for triangulation are NOT included.

**No `stationId` filter on observations** -- Lightning observations are triangulated positions, not tied to a single station.

### Sensordata Collection (Raw Sensor Readings)

Each entry is what a single sensor detected, including direction (azimuth) from sensor to the strike.

Response properties: `sensorId`, `amp`, `strokes`, `direction` (string, true-north based azimuth), `created`, `observed`.

Geometry is derived from the sensor's location, NOT the lightning position.

Sort order supports `sortorder=observed,DESC` for both observation and sensordata.

### Station Collection

Station sort uses `sortorder=lastHeartbeat,DESC` (unique to lightning):
```
# Active stations sorted by most recent heartbeat
?status=Active&datetime=2024-01-01T00:00:00Z/..&sortorder=lastHeartbeat,DESC
```

Response includes `lastHeartbeat` -- a timestamp renewed every 1-2 minutes for active stations. This is the key field for determining if a station is currently operational.

Station properties: `sensorId` (the sensor number), `stationId`, `name`, `owner`, `country`, `status`, `lastHeartbeat`, `type`, `operationFrom`, `operationTo`, `validFrom`, `validTo`.

## Common Patterns Across All Three APIs

### Period Parameter Availability

| Collection | MetObs | OceanObs | Lightning |
|-----------|--------|----------|-----------|
| observation | Yes | Yes | Yes |
| sensordata | N/A | N/A | Yes |
| station | No | No | No |

### Sort Parameter Availability

| Collection | MetObs | OceanObs | Lightning |
|-----------|--------|----------|-----------|
| observation | `observed,DESC/ASC` | `observed,DESC/ASC` | `observed,DESC/ASC` |
| sensordata | N/A | N/A | `observed,DESC/ASC` |
| station | No | No | `lastHeartbeat,DESC` |

### Data Freshness Windows

- MetObs observations: Typically updated every 10 minutes
- OceanObs observations: Varies by station, typically 10-60 minutes
- Lightning observations: Near real-time as strikes occur
- Tidewater predictions: Pre-computed for months ahead
