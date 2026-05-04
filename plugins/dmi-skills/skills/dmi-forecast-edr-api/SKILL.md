---
name: dmi-forecast-edr-api
description: >
  Reference for DMI's Forecast Data EDR (Environmental Data Retrieval) API. Covers point queries,
  area queries, model instances, output formats (CoverageJSON/GeoJSON/NetCDF/GRIB), coordinate
  reference system handling (CRS84 vs native Lambert), wind parameter rotation, and ensemble
  forecasts. This is the most complex DMI API due to its multi-model, multi-format, multi-CRS
  nature. Use for getting specific forecast parameters at specific locations or areas.

  TRIGGER THIS SKILL WHEN:
  - Getting a weather forecast for a specific GPS coordinate
  - Getting forecast data for a geographic area (bounding box cube query)
  - Choosing between CoverageJSON, GeoJSON, NetCDF, or GRIB output formats
  - Working with native Lambert coordinates (HARMONIE DINI/IG models)
  - Understanding wind-parameter rotation from Lambert to CRS84
  - Querying a specific forecast model run (instance) rather than the latest
  - Working with ensemble forecast data (EPS means, percentiles, probabilities)
  - Getting wave height/period/direction forecasts (WAM model)
  - Getting storm surge sea-level deviation forecasts (DKSS model)
  - Understanding why an area query returns null for seemingly valid coordinates
  - Migrating from /instance/ to /instances/ (deprecated path)

  SYMPTOMS:
  - Agent queries HARMONIE DINI/IG cube with crs=crs84 and gets an error
  - Agent receives wind data that doesn't align with expectations (unrotated vectors)
  - Agent uses /instance/ instead of /instances/ (deprecated path)
  - Agent expects CoverageJSON output from CRS84 cube queries on DINI/IG (only GeoJSON works)
  - Agent queries a position over sea and gets data for land (closest-point behaviour)
  - Agent queries DKSS/WAM with crs=native (only crs84 supported)
  - Agent expects the same parameter names across all collections
  - Agent doesn't know about the {collectionId}/instances endpoint for listing available runs
  - Agent tries to paginate EDR results (EDR doesn't use limit/offset)
  - Agent queries parameter-name without checking available parameters for the collection
metadata:
  version: 0
---

# DMI Forecast EDR API

**Core principle:** The EDR API provides the same underlying forecast data as Forecast STAC, but instead of downloading full GRIB files, you query for specific parameters at specific locations or areas. The tradeoff is CRS complexity -- HARMONIE models use Lambert projections that require careful coordinate handling.

**Swagger:** `https://opendataapi.dmi.dk/v1/forecastedr/swagger-ui/index.html`
**Base path:** `/v1/forecastedr`
**Standard:** OGC API - Environmental Data Retrieval (EDR)

## Collections (Models)

Same models as Forecast STAC, minus ML (model level) variants. Plus ensemble variants:

### HARMONIE (Weather)

| Collection | Area | Notes |
|-----------|------|-------|
| `harmonie_dini_sf` | DINI area (Denmark+) | Surface parameters |
| `harmonie_dini_pl` | DINI area (Denmark+) | Pressure level parameters |
| `harmonie_dini_eps_means` | DINI area | Ensemble mean forecasts |
| `harmonie_dini_eps_percentiles` | DINI area | Ensemble percentile forecasts |
| `harmonie_dini_eps_probabilities` | DINI area | Ensemble probability forecasts |
| `harmonie_ig_sf` | Greenland | Surface parameters |
| `harmonie_ig_pl` | Greenland | Pressure level parameters |

### WAM (Wave)

| Collection | Area |
|-----------|------|
| `wam_dw` | Danish Waters |
| `wam_nsb` | North Sea + Baltic |
| `wam_natlant` | North Atlantic |

### DKSS (Storm Surge)

| Collection | Area |
|-----------|------|
| `dkss_nsbs` | North Sea Baltic Sea |
| `dkss_idw` | Inner Danish Waters |
| `dkss_ws` | Wadden Sea |
| `dkss_lf` | Limfjord |
| `dkss_lb` | Little Belt |
| `dkss_if` | Roskilde / Isefjord |

## Query Types

### Position Query (`/collections/{collectionId}/position`)

Returns forecast data for the **single grid point closest** to the given coordinate.

```
# Temperature at the closest point to Copenhagen (CRS84)
/collections/harmonie_dini_sf/position?coords=POINT(12.561%2055.715)&crs=crs84&parameter-name=temperature-2m

# Same query with native Lambert coordinates for DINI
/collections/harmonie_dini_sf/position?coords=POINT(1269%202108)&crs=native&parameter-name=temperature-0m
```

**Important:** The `coords` parameter uses space (not comma) between longitude and latitude: `POINT(lon lat)`.

**Closest-point behavior:** The returned point is the nearest grid point, which may be in a different geographic context. Example: querying a point over water may return the closest land point. For DKSS/WAM, points over land return null values even if within the model bbox.

### Cube Query (`/collections/{collectionId}/cube`)

Returns forecast data for a **geographic area** defined by a bounding box, in a gridded format.

```
# Water temperature and salinity in an area
/collections/dkss_nsbs/cube?bbox=11,55,12,56&crs=crs84&parameter-name=water-temperature,salinity
```

### Bbox Query (`/collections/{collectionId}/bbox`) -- Experimental

Less strict version of cube that allows CRS84 queries on HARMONIE models (DINI/IG) with CoverageJSON or NetCDF output. Useful when you need gridded CRS84 data from Lambert models.

Special parameters: `latitude`, `longitude` (return CRS84 coords for each grid point -- query once and cache).

```
# Temperature with latitude/longitude for grid orientation
/collections/harmonie_dini_sf/bbox?bbox=10,51,20,60&parameter-name=temperature-2m,latitude,longitude&crs=crs84&f=CoverageJSON&datetime=2024-09-16T09:00:00.000Z
```

### GRIB Query (`/collections/{collectionId}/grib`) -- Experimental

Returns filtered parameters in GRIB format. No geographic filtering -- entire model area is returned. Useful for getting smaller GRIB files with only the parameters you need.

```
# Complete GRIB forecast for temperature-2m
/collections/harmonie_dini_sf/grib?parameter-name=temperature-2m

# 3-hour window of temperature at 2m and 50m
/collections/harmonie_dini_sf/grib?parameter-name=temperature-2m,temperature-50m&datetime=2024-08-23T18:00:00Z/2024-08-23T20:00:00Z
```

## Instances (Model Runs)

Each forecast execution is an "instance". Available runs are listed at:

```
/collections/{collectionId}/instances
```

Query a specific run by adding the instance path:

```
# Specific model run from 2023-03-14 00:00 UTC
/collections/harmonie_dini_sf/instances/2023-03-14T000000Z/position?coords=POINT(12.561 55.715)&parameter-name=temperature-0m
```

**Without instance:** Queries run against the **latest available** model run.

**Deprecated path:** `/collections/{collectionId}/instance/{instanceId}` (singular) is deprecated -- use `/collections/{collectionId}/instances/{instanceId}` (plural).

**Instance format:** `YYYY-MM-DDTHHMMSSZ` (e.g. `2023-03-14T000000Z`)

| Model | Run Schedule (UTC) | Data Retention |
|-------|-------------------|----------------|
| HARMONIE | 00, 03, 06, 09, 12, 15, 18, 21 | 24 hours |
| WAM | 00, 06, 12, 18 | 24 hours |
| DKSS | 00, 06, 12, 18 | 24 hours |

## Output Formats (`f` parameter)

| Format | Parameter | Best For | Limitations |
|--------|-----------|----------|-------------|
| **CoverageJSON** | Default (omit `f`) | Large spatial data, efficient grid format | Cannot return gridded CRS84 for DINI/IG cube queries |
| **GeoJSON** | `f=GeoJSON` | Simplicity, CRS84 output from any model | 10x+ larger payload than CoverageJSON |
| **NetCDF** | `f=NetCDF` | Binary efficiency, projection metadata | `/bbox` endpoint only in practice |
| **GRIB** | `/grib` endpoint | Standard binary format | Whole model area only, no spatial filtering |

**Format selection rule:**
- WAM/DKSS: Use CoverageJSON (natively CRS84, no restriction)
- HARMONIE DINI/IG position query: CoverageJSON works fine with CRS84
- HARMONIE DINI/IG area query: Use GeoJSON for CRS84, or CoverageJSON with `crs=native`
- Need projection-aware binary: Use `/bbox` with `f=NetCDF` or `/grib`

## CRS Handling (Critical)

### WAM and DKSS
- **Native CRS:** CRS84 (geographic lat/lon)
- **Supported `crs`:** `crs84` only
- No CRS complications -- queries and responses are straightforward

### HARMONIE DINI and IG
- **Native CRS:** Lambert conformal conic projection (DINI and IG use different projections)
- **Supported `crs`:** Both `crs84` and `native`

| Query Type | crs=native | crs=crs84 |
|-----------|-----------|-----------|
| Position, CoverageJSON | Works (native grid coords) | Works (single point, no grid issue) |
| Position, GeoJSON | Works | Works |
| Cube, CoverageJSON | Works (native grid) | **ERROR** (cannot return non-CRS84 grid in CoverageJSON) |
| Cube, GeoJSON | Works | Works (but payload is much larger) |
| Bbox, CoverageJSON | Works | Works (experimental: projects coordinates) |
| Bbox, NetCDF | Works | Works (experimental: projection in file metadata) |

**Native coordinate interpretation for DINI/IG cube queries:**
The OpenAPI/WKT states coordinates in meters, but DINI and IG native coordinates are actually in **kilometers**. Example: `POINT(1269 2108)` represents ~1269 km east, ~2108 km north within the Lambert grid.

**Discovering model CRS:** Query `/collections` or `/collections/{collectionId}` to get the WKT and CRS information for each model.

## Wind Parameter Handling

HARMONIE DINI/IG wind parameters have special behavior:

### When querying with crs=crs84:
- Wind u/v components are **combined and rotated** from Lambert to geographic
- Available parameters: `wind-speed-10m`, `wind-dir-10m`, `wind-speed-50m`, `wind-dir-50m`, etc.
- The rotation is done automatically by the service

### When querying with crs=native:
- Wind parameters are in native Lambert u/v components
- Available: `wind-10m-u`, `wind-10m-v`, `wind-50m-u`, `wind-50m-v`, etc.
- Combined `wind-speed`/`wind-direction` parameters are **NOT available** with native CRS
- You must do the Lambert-to-geographic rotation yourself after receiving the data

### When querying u/v directly with crs=crs84:
- `wind-10m-u` and `wind-10m-v` parameters are returned but **NOT corrected** for CRS
- They remain in native values even though CRS is set to CRS84
- This is an exception to be aware of

## Parameter Names

Parameters are collection-specific. Each collection's available parameters are documented at:
```
/collections/{collectionId}
```

**Common DINI Surface parameters:**
- `temperature-0m`, `temperature-2m`, `temperature-50m` -- Temperature at heights
- `wind-speed-10m`, `wind-dir-10m` -- Wind at 10m (CRS84 only)
- `wind-10m-u`, `wind-10m-v` -- Wind components (native or uncorrected CRS84)
- `pressure-sealevel` -- Pressure at sea level
- `relative-humidity-2m` -- Relative humidity at 2m
- `low-cloud-cover`, `medium-cloud-cover`, `high-cloud-cover`, `total-cloud-cover`
- `precip-1h`, `precip-3h`, `precip-6h`, `precip-dur-past10min`
- `snow-depth` -- Snow depth
- `visibility` -- Visibility
- `land-percent` -- Fraction of land in grid cell (technical parameter, use for land/sea masking)

The height suffix in parameter names acts as the z-axis: `temperature-0m`, `temperature-2m`, `temperature-50m` are the same parameter at different heights.

**Common DKSS parameters:**
- `water-temperature` -- Water temperature
- `salinity` -- Salinity
- `sea-mean-deviation` -- Deviation of sea-level from mean
- `current-speed`, `current-dir` -- Current speed and direction

**Common WAM parameters:**
- `sig-wave-height` -- Significant wave height
- `mean-wave-dir` -- Mean wave direction
- `mean-wave-period` -- Mean wave period
- `wind-speed`, `wind-dir` -- Wind speed and direction at surface

## Datetime Filtering

The `datetime` parameter filters which forecast steps are returned. Both ends inclusive.

Without datetime, all forecast steps for the model run are returned (up to 60+ steps for HARMONIE).

```
# Only forecast steps between 2024-01-01 12:00 and 18:00
&datetime=2024-01-01T12:00:00Z/2024-01-01T18:00:00Z

# All steps from 12:00 onwards
&datetime=2024-01-01T12:00:00Z/..
```

## Response Structure

### CoverageJSON (Default)

Gridded data with axes `t` (time), `x`, `y`. For HARMONIE native CRS, x/y axes lack CRS metadata (CoverageJSON cannot encode Lambert parameters). Interpret x/y as Lambert coordinates.

Parameters in the `ranges` section. Step times in the `t` axis values.

### GeoJSON

FeatureCollection with one Feature per grid point per forecast step. Each feature has:
```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [lon, lat] },
  "properties": {
    "temperature-2m": 280.93,
    "wind-speed-10m": 6.07,
    "step": "2023-10-26T06:00:00.000Z"
  }
}
```

The `step` property in each feature identifies the forecast time.

## Common Pitfalls

1. **Null values in DKSS/WAM:** Model areas include land pixels where ocean parameters are null. Check `land-percent` (for HARMONIE) or verify the point is over water.

2. **Position "closest point" drift:** The returned point may be far from the queried point. Use cube/bbox queries to find the nearest non-null point and interpolate.

3. **CoverageJSON + CRS84 + area query on DINI/IG:** This combination fails because CoverageJSON cannot represent a non-rectilinear CRS84 grid. Use GeoJSON or the /bbox endpoint instead.

4. **Wrong instance path:** `/instance/` (singular) is deprecated. Always use `/instances/` (plural).

5. **Missing parameters:** Not all parameters are available on all collections. Always query `/collections/{collectionId}` first to see available parameters.

6. **DINI vs IG coordinates:** DINI and IG have different native coordinate systems. Don't use DINI native coords with IG collections, or vice versa.

7. **Time range too wide for area queries:** Large time ranges times large areas times many parameters = huge responses. Use `datetime` to narrow forecast step range.
