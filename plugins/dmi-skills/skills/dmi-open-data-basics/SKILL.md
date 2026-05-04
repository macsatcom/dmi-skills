---
name: dmi-open-data-basics
description: >
  Foundation knowledge about the Danish Meteorological Institute's (DMI) Open Data API platform.
  Covers the shared infrastructure, conventions, and patterns used by all 7 DMI APIs:
  Meteorological Observations, Oceanographic Observations, Lightning Data, Climate Data,
  Radar Data, Forecast Data STAC, and Forecast Data EDR.

  TRIGGER THIS SKILL WHEN:
  - Starting any work with DMI Open Data APIs for the first time
  - Need to understand base URLs, authentication, or rate limits
  - Paginating results across any DMI API
  - Handling time formats and timezone conventions
  - Accessing Swagger/OpenAPI specifications
  - Troubleshooting 429 (rate limit) or 4XX errors
  - Choosing the right response format (GeoJSON, CoverageJSON, STAC, GRIB, HDF5, NetCDF)

  SYMPTOMS:
  - Agent uses old hostname dmigw.govcloud.dk instead of opendataapi.dmi.dk
  - Agent adds unnecessary authentication headers or API keys
  - Agent doesn't paginate and hits the 500,000 max offset limit
  - Agent uses comma as decimal separator in coordinates (e.g. 55,7 instead of 55.7)
  - Agent doesn't URL-encode the "+" in timezone offsets (must use %2B)
  - Agent uses non-UTC timestamps without understanding DMI's local timezone conventions
  - Agent tries to use the wrong version prefix (e.g. /v1/ for v2 APIs)
metadata:
  version: 0
---

# DMI Open Data API Platform Basics

**Core principle:** All DMI Open Data APIs live at `opendataapi.dmi.dk`, require **no authentication**, enforce a shared rate limit, use RFC3339 timestamps, and expose their interfaces via OpenAPI/Swagger. Understanding this shared foundation avoids errors across all 7 APIs.

## Base URLs

| API Group | Base Path | Version | Standard |
|-----------|-----------|---------|----------|
| Meteorological Observations | `/v2/metObs` | v2 | OGC API - Features |
| Oceanographic Observations | `/v2/oceanObs` | v2 | OGC API - Features |
| Lightning Data | `/v2/lightningdata` | v2 | OGC API - Features |
| Climate Data | `/v2/climateData` | v1* | OGC API - Features |
| Radar Data | `/v1/radardata` | v1 | STAC API |
| Forecast Data (STAC) | `/v1/forecastdata` | v1 | STAC API |
| Forecast Data (EDR) | `/v1/forecastedr` | v1 | OGC API - EDR |

*Note: Climate Data API reports version "1.0" in its OpenAPI spec despite using the `/v2/` path prefix. The path is authoritative.

**Old hostname:** `dmigw.govcloud.dk` is deprecated and still requires authentication. Always use `opendataapi.dmi.dk`.

## Authentication

**No authentication required.** APIs are fully open. Respect the [Terms of Use](https://www.dmi.dk/friedata/dokumentation/terms-of-use).

## Rate Limiting

- **500 requests per 5 seconds** across all APIs
- Exceeded limit returns **HTTP 429**
- No per-API isolation -- the limit is shared across all API calls to `opendataapi.dmi.dk`

## Pagination

All APIs except Forecast EDR use `limit` and `offset` query parameters:

- `limit`: Maximum results per page (default: **1000**, maximum: **300,000**)
- `offset`: Results to skip before returning (default: 0)

**Per-API maximum offsets:**

| API | Max Offset |
|-----|-----------|
| Meteorological Observations | 500,000 |
| Oceanographic Observations | 1,000,000 |
| Lightning Data | 1,000,000 |
| Climate Data | 500,000 |
| Radar Data | 1,000,000 |
| Forecast Data STAC | 1,000,000 |
| Forecast Data EDR | N/A (no pagination) |

**Critical pagination rule:** The maximum retrievable window is `maxOffset + maxLimit`. For datasets larger than this, split requests by `datetime` ranges or use the bulk download service.

The response includes `links` with `rel="self"` and `rel="next"` for navigation:
```json
"links": [
  { "href": "...?limit=100&offset=0", "rel": "self" },
  { "href": "...?limit=100&offset=100", "rel": "next" }
]
```

**Forecast EDR API** does not support pagination. Its queries return the full result directly.

## Response Formats

| Format | Used By | Characteristics |
|--------|---------|-----------------|
| **GeoJSON** | MetObs, OceanObs, Lightning, Climate, Radar, Forecast STAC | All Feature APIs; human-readable JSON |
| **CoverageJSON** | Forecast EDR (default) | Compact grid format; efficient for large spatial data |
| **GeoJSON** | Forecast EDR (via `f=GeoJSON`) | Simpler format; 10x+ larger payload than CoverageJSON |
| **STAC Items** | Radar, Forecast STAC | Augmented GeoJSON with `asset.data.href` download links |
| **HDF5** | Radar (`/download/<file>`) | Binary format for radar imagery |
| **GRIB** | Forecast STAC (`/download/<file>`), Forecast EDR (`/grib`) | Binary format for forecast model data |
| **NetCDF** | Forecast EDR (via `f=NetCDF`) | Binary format with native projection support |

Response wrappers always include `timeStamp`, `numberReturned`, and `links`.

## Time Handling

All APIs use **RFC3339** format (ISO 8601 subset): `2023-10-25T15:10:00Z`.

**Timezones:**
- Most APIs return times in **UTC** (suffix `Z`)
- Climate Data API may return times in local timezones for certain parameters
- Danish summer time is **UTC+2** (winter: UTC+1)

**URL encoding requirement:** The `+` sign in timezone offsets MUST be URL-encoded as `%2B`:
```
# Correct
datetime=2019-01-01T00:00:00%2B02:00/2020-01-01T00:00:00%2B02:00

# Wrong (will fail)
datetime=2019-01-01T00:00:00+02:00/2020-01-01T00:00:00+02:00
```

**Datetime range syntax:**
- Closed range: `2023-01-01T00:00:00Z/2023-12-31T23:59:59Z` (inclusive both ends)
- Open start: `../2023-12-31T23:59:59Z`
- Open end: `2023-01-01T00:00:00Z/..`
- Exact match: `2023-01-01T00:00:00Z`
- Omit entirely for no time filter

## Bounding Box (bbox)

Format: `bbox=lonSW,latSW,lonNE,latNE` (southwest corner, then northeast corner)
- Longitude: -180.0 to 180.0
- Latitude: -90.0 to 90.0
- **Use decimal point** (`.`), NOT comma (`,`) as the decimal separator
- Denmark coverage: `bbox=7,54,16,58`

CRS is always CRS84 (longitude-latitude). Explicit: `bbox-crs=http://www.opengis.net/def/crs/OGC/1.3/CRS84`

## OpenAPI / Swagger Access

Every API has a Swagger UI:
- MetObs: `https://opendataapi.dmi.dk/v2/metObs/swagger-ui/index.html`
- OceanObs: `https://opendataapi.dmi.dk/v2/oceanObs/swagger-ui/index.html`
- Lightning: `https://opendataapi.dmi.dk/v2/lightningdata/swagger-ui/index.html`
- Climate: `https://opendataapi.dmi.dk/v2/climateData/swagger-ui/index.html`
- Radar: `https://opendataapi.dmi.dk/v1/radardata/swagger-ui/index.html`
- Forecast STAC: `https://opendataapi.dmi.dk/v1/forecastdata/swagger-ui/index.html`
- Forecast EDR: `https://opendataapi.dmi.dk/v1/forecastedr/swagger-ui/index.html`

**Retrieve raw OpenAPI JSON** by requesting `/api` with `Accept: application/json`:
```bash
curl -H "Accept: application/json" "https://opendataapi.dmi.dk/v2/climateData/api"
```

Without the Accept header, the `/api` endpoint redirects to Swagger UI.

## Shared Query Parameter Patterns

These parameters appear across multiple OGC Features APIs (MetObs, OceanObs, Lightning, Climate):

| Parameter | Description |
|-----------|-------------|
| `limit` | Max results (default 1000, max 300000) |
| `offset` | Skip N results before returning |
| `datetime` | RFC3339 time range filter |
| `bbox` | Bounding box: `lonSW,latSW,lonNE,latNE` |
| `bbox-crs` | CRS for bbox (always CRS84) |
| `stationId` | Filter to specific station |
| `parameterId` | Filter to specific parameter |
| `sortorder` | Sort: `<field>,ASC` or `<field>,DESC` |
| `status` | Filter stations: `Active` or `Inactive` |

## API Standards

- **OGC API - Features** (MetObs, OceanObs, Lightning, Climate): `/collections/{name}/items` pattern with GeoJSON FeatureCollection responses
- **STAC API** (Radar, Forecast): `/collections/{name}/items` pattern returning STAC Items with download links in `asset.data.href`
- **OGC API - EDR** (Forecast): `/collections/{name}/{queryType}` pattern (query types: `position`, `cube`, `bbox`) returning CoverageJSON or GeoJSON
