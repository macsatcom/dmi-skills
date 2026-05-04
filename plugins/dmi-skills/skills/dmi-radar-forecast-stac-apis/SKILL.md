---
name: dmi-radar-forecast-stac-apis
description: >
  Reference for DMI's STAC-based binary data APIs: Radar Data API and Forecast Data STAC-API.
  Both follow the STAC API standard and return item listings with download links to binary files
  (HDF5 for radar, GRIB for forecast). These APIs are for discovering and downloading files.

  TRIGGER THIS SKILL WHEN:
  - Downloading weather radar imagery (composite, volume, or pseudo-CAPPI scans)
  - Downloading forecast model data files in GRIB format
  - Selecting the correct radar scan type (fullRange 240km vs doppler 120km)
  - Choosing the right forecast model collection (HARMONIE, WAM, DKSS)
  - Filtering forecast data by modelRun (start time of a specific forecast execution)
  - Understanding radar data retention (180 days) vs forecast data retention (48 hours)
  - Building a radar image processing pipeline
  - Building a forecast data processing pipeline

  SYMPTOMS:
  - Agent tries to download radar/forecast data as JSON (must use /download/<filename>)
  - Agent expects JSON observations from radar/forecast STAC items (they return metadata+links)
  - Agent uses wrong scanType (e.g. doppler on composite, or fullRange expecting longer range)
  - Agent queries forecast STAC without modelRun filter and gets results from all runs
  - Agent doesn't understand the difference between harmonie_dini and harmonie_ig
  - Agent confuses modelRun (forecast start) with datetime (forecast step time)
  - Agent expects radar data older than 180 days
  - Agent tries to get forecast data older than 48 hours
  - Agent downloads GRIB files without understanding how to parse them
  - Agent uses stationId filter on composite radar (composite uses all stations)
metadata:
  version: 0
---

# DMI Radar & Forecast STAC APIs

**Core principle:** These APIs are for **discovering metadata and downloading binary files**. They return STAC Items (augmented GeoJSON) that contain download links. The actual data is in HDF5 (radar) or GRIB (forecast) format -- you download it, you don't parse it from the API response.

## Radar Data API

**Swagger:** `https://opendataapi.dmi.dk/v1/radardata/swagger-ui/index.html`
**Base path:** `/v1/radardata`
**Standard:** STAC API v1.0.0-beta.4

### Collections

| Collection | Description |
|-----------|-------------|
| `composite` | Denmark-wide composite from all radar stations |
| `pseudoCappi` | Pseudo-CAPPI (Constant Altitude Plan Position Indicator) for single station |
| `volume` | Full volume scan for single station |

### Scan Types (`scanType`)

| Value | Range | Available On |
|-------|-------|-------------|
| `fullRange` | 240 km radius | `composite`, `volume` |
| `doppler` | 120 km radius | `composite`, `volume` |

**Critical:** `scanType` is NOT available on `pseudoCappi` -- pseudoCappi items don't have a scanType field.

```
# Full-range composite scans in last hour
?scanType=fullRange&datetime=2024-01-01T12:00:00Z/..&sortorder=datetime,DESC

# Doppler volume scans from station 06194
?scanType=doppler&stationId=06194
```

### Station Filtering (`stationId`)

- `stationId` works on `volume` and `pseudoCappi` collections (single-station data)
- `stationId` does NOT work on `composite` (composite merges all stations)
- Station list: DMI documentation at radar stations list

### Data Retention

Radar data is retained for **~180 days**. Older queries return empty results.

### Response Structure (STAC Item)

Each feature is a STAC Item with:
```json
{
  "type": "Feature",
  "stac_version": "1.0.0",
  "collection": "composite",
  "id": "dk.com.202310260915.500_max.h5",
  "properties": {
    "datetime": "2023-10-26T09:15:00Z",
    "created": "2023-10-26T09:27:09.383Z",
    "scanType": "doppler"
  },
  "asset": {
    "data": {
      "href": "https://opendataapi.dmi.dk/v1/radardata/download/dk.com.202310260915.500_max.h5",
      "title": "Radar file download resource",
      "type": "application/x-hdf5",
      "roles": ["data"]
    }
  }
}
```

**Download the file** using the `asset.data.href` URL:
```bash
curl -O "https://opendataapi.dmi.dk/v1/radardata/download/dk.com.202310260915.500_max.h5"
```

### File Format: HDF5

Radar files are in HDF5 format. You need HDF5 libraries (e.g., `h5py` in Python, `hdf5r` in R, GDAL for GIS) to read them.

### File Naming Convention

Composite files: `dk.com.YYYYMMDDHHMM.500_max.h5`
Volume files: `dk.<stationId>.vol.YYYYMMDDHHMM.500_max.h5`

## Forecast Data STAC-API

**Swagger:** `https://opendataapi.dmi.dk/v1/forecastdata/swagger-ui/index.html`
**Base path:** `/v1/forecastdata`
**Standard:** STAC API v1.0.0-beta.4

### Model Collections

Three model types, each with multiple area collections:

#### HARMONIE (Weather Model)

| Collection | Area | Level |
|-----------|------|-------|
| `harmonie_dini_sf` | Denmark + surrounding (DINI) | Surface |
| `harmonie_dini_ml` | Denmark + surrounding (DINI) | Model levels |
| `harmonie_dini_pl` | Denmark + surrounding (DINI) | Pressure levels |
| `harmonie_ig_sf` | Greenland (IG) | Surface |
| `harmonie_ig_ml` | Greenland (IG) | Model levels |
| `harmonie_ig_pl` | Greenland (IG) | Pressure levels |

**DINI** = Denmark, Iceland, Netherlands, Ireland area. **IG** = Greenland area.

#### WAM (Wave Model)

| Collection | Area |
|-----------|------|
| `wam_dw` | Danish Waters |
| `wam_nsb` | North Sea + Baltic |
| `wam_natlant` | North Atlantic |

#### DKSS (Storm Surge Model)

| Collection | Area |
|-----------|------|
| `dkss_nsbs` | North Sea Baltic Sea |
| `dkss_idw` | Inner Danish Waters |
| `dkss_ws` | Wadden Sea |
| `dkss_if` | Roskilde / Isefjord |
| `dkss_lf` | Limfjord |
| `dkss_lb` | Little Belt |

### Model Run (`modelRun`)

Forecasts are executed periodically. The `modelRun` parameter specifies which forecast execution to query:

| Model | Run Times (UTC) |
|-------|-----------------|
| HARMONIE | 00, 03, 06, 09, 12, 15, 18, 21 |
| WAM | 00, 06, 12, 18 |
| DKSS | 00, 06, 12, 18 |

```
# All WAM Danish Waters forecast steps from the 2024-01-01 12:00Z run
?modelRun=2024-01-01T12:00:00Z

# Forecast steps between 24-48h from that run
?modelRun=2024-01-01T12:00:00Z&datetime=2024-01-02T12:00:00Z/2024-01-03T12:00:00Z
```

**Critical distinction:**
- `modelRun` = when the forecast was computed (forecast start time)
- `datetime` / `properties.datetime` = the forecast step time (what time is being forecast)

Without `modelRun`, you get results from ALL recent model runs mixed together.

### Data Retention

Forecast STAC data is retained for **48 hours**. Model runs older than 48 hours are purged.

### File Format: GRIB

Forecast files are in GRIB format (v1 or v2 depending on model). Parse with tools like `cfgrib` (Python), `wgrib2`, or GDAL.

### Download Resume Support

Forecast downloads support HTTP Range requests. Validate by comparing `content-length` header with downloaded size:
```bash
curl -H "Range: bytes=1024-" -O "https://..."
```

### Coordinate System Note

Forecast model coordinates use the **model's native grid**, NOT WGS84. The coordinates in the GeoJSON geometry are model-coordinates interpreted as if they were WGS84. For precise georeferencing, read the projection metadata from the GRIB file itself.

## Common STAC Patterns

### Response Wrapper

Both APIs return:
```json
{
  "type": "FeatureCollection",
  "features": [...],
  "timeStamp": "2023-10-26T09:28:49Z",
  "numberReturned": 1,
  "links": [...]
}
```

### Pagination

Standard `limit`/`offset` with max offset of 1,000,000 for both APIs.

### Sorting

Sort by `datetime` (the timestamp of the data, not creation time):
```
?sortorder=datetime,DESC
```

### Download Pattern

1. Query `/collections/{name}/items` to find the file
2. Extract `features[i].asset.data.href`
3. Download from that URL

Do NOT attempt to extract data from the STAC item JSON -- it only contains metadata and links.

### Bounding Box

Works on all collections. Note that bbox selects files where the file's covered area **intersects** the bbox. For composite radar files covering all of Denmark, any bbox touching Denmark will match.
