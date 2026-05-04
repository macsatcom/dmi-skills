---
name: dmi-climate-data-api
description: >
  Reference for DMI's Climate Data API. Covers station values, municipality values, 10km/20km
  grid values, and country values -- all with time aggregation, climate normals, reference values,
  and quality control. Unlike the observation APIs, this API serves aggregated/calculated data
  with complex time resolution concepts.

  TRIGGER THIS SKILL WHEN:
  - Querying climate normal values (30-year averages like 1991-2020)
  - Querying reference values (10-year averages like 2011-2020)
  - Getting monthly/seasonal/annual averaged meteorological values
  - Getting municipality-level climate statistics
  - Getting gridded climate data (10km or 20km Danish national grid)
  - Getting country-level climate averages
  - Filtering climate data by time resolution (hour/day/month/year/10years/30years)
  - Filtering by quality control status (manual vs none)
  - Handling Greenland climate data with validity flags
  - Understanding the difference between climateData stationId vs metObs stationId

  SYMPTOMS:
  - Agent queries climateData expecting real-time observations (use metObs instead)
  - Agent uses "observed" instead of "from"/"to" for climate data time ranges
  - Agent tries to sort by "observed" instead of "from"
  - Agent expects all parameters available at all time resolutions
  - Agent doesn't understand that 30years/10years values have timePeriod (month/season/annual)
  - Agent uses municipalityId without the required "0" prefix (e.g. "147" instead of "0147")
  - Agent ignores duplicate station values (use most recent "created" timestamp)
  - Agent confuses climateData stations with metObs stations (different station lists)
  - Agent filters Greenland data without understanding the validity field
  - Agent uses bbox on municipality/country/grid collections (bbox is for station collections)
metadata:
  version: 0
---

# DMI Climate Data API

**Core principle:** Unlike real-time observation APIs, the Climate Data API serves **aggregated and calculated** values -- hourly/daily/monthly/yearly averages, climate normals (30-year), and reference values (10-year) -- at station, municipality, grid cell, and country levels.

**Swagger:** `https://opendataapi.dmi.dk/v2/climateData/swagger-ui/index.html`
**Base path:** `/v2/climateData`

## Collections

| Collection | Geographic Coverage | Description |
|-----------|-------------------|-------------|
| `station` | Points | Individual weather stations |
| `stationValue` | Points | Aggregated values per station |
| `municipalityValue` | Danish municipalities | Values per municipality |
| `10kmGridValue` | Denmark 10km grid | Grided values (Danish national grid) |
| `20kmGridValue` | Denmark 20km grid | Grided values (Danish national grid) |
| `countryValue` | Whole country | Country-level averages |

## Time Resolution (`timeResolution`)

The `timeResolution` parameter controls the aggregation level. MUST be specified for most meaningful queries.

| Resolution | Collection Support | Meaning |
|-----------|-------------------|---------|
| `hour` | stationValue | Hourly averaged/aggregated values |
| `day` | stationValue, municipalityValue, 10kmGridValue, 20kmGridValue, countryValue | Daily values |
| `month` | stationValue | Monthly values |
| `year` | stationValue | Yearly values |
| `10years` | municipalityValue, 10kmGridValue, 20kmGridValue | 10-year reference period (2011-2020) |
| `30years` | stationValue | 30-year climate normal period |

```
# Hourly mean temperature for station 06180
?stationId=06180&parameterId=mean_temp&timeResolution=hour

# Daily mean temperature for municipality Frederiksberg
?municipalityId=0147&parameterId=mean_temp&timeResolution=day
```

**Critical timeResolution behavior:**
- `hour` values have specific timestamps in `from`/`to`
- `day`, `month`, `year` values aggregate over their respective periods
- `10years` and `30years` values span the full period with `timePeriod` indicating month/season/annual breakdown

## Climate Normals vs Reference Values

When querying `10years` or `30years` resolutions, the response includes:

- `normalOrReference`: Either `"Climate normal"` or `"Reference value"`
- `timePeriod`: One of `"January"`, `"February"`, ..., `"December"`, `"DecJanFeb"`, `"MarAprMay"`, `"JunJulAug"`, `"SepOctNov"`, `"Annual"`

```
# 30-year climate normal for mean temperature at station 04330 (1991-2020)
?timeResolution=30years&stationId=04330&parameterId=mean_temp&datetime=1991-01-01T00:00:00Z/1991-01-01T00:00:00Z
# Returns 17 values: 12 months + 4 seasons + 1 annual
```

**Key gotcha:** For 30-year normals, you MUST pass a `datetime` that falls within the normal period (e.g., `1991-01-01T00:00:00Z` for 1991-2020). Use a single date (not a range) to get all time periods.

## Time Fields: `from` and `to` (NOT `observed`)

Climate data uses `from`/`to` for time spans, not `observed`:
- `from` -- Start of the aggregation period
- `to` -- End of the aggregation period
- `created` -- When the database record was created
- `calculatedAt` -- When DMI computed the value

**Sort by `from`**, not `observed`:
```
?sortorder=from,DESC
```

## Station Value Collection (`/collections/stationValue/items`)

This is the most-used collection. Query parameters: `stationId`, `datetime`, `parameterId`, `timeResolution`, `limit`, `offset`, `bbox`, `bbox-crs`, `sortorder`, `qcStatus`, `validity`

### Datetime Filtering Semantics (Climate-Specific)

The `datetime` filter selects values where `from` falls within the specified interval. Both ends inclusive.

```
# Example: datetime=2004-03-12T14:00:00Z/2004-04-14T15:00:00Z returns:
#   - All hour values in range
#   - Day values from 2004-03-13 through 2004-04-14
#   - The month value for 2004-04 (starts within range)
```

This means a day value starting at `2004-03-12T00:00:00Z` would be EXCLUDED if the range starts at `2004-03-12T14:00:00Z`.

### Duplicate Station Values

If two station values exist with the same `stationId`, `from`, `to`, `parameterId`, and `timeResolution`, the one with the **most recent `created` timestamp** is authoritative. This handles data corrections and re-calculations.

### Quality Control (`qcStatus`)

| Value | Meaning |
|-------|---------|
| `manual` | Manually quality controlled by DMI's climatologists |
| `none` | No quality control performed (raw calculated values) |

```
# Only manually QC'd values
?qcStatus=manual

# Only valid, manually QC'd values (Greenland)
?qcStatus=manual&validity=true
```

### Validity (`validity`)

Primarily for **Greenland** climate data. Boolean field indicating whether DMI's climatologists consider the value valid.

- `validity=true` -- Only valid values
- No filter -- All values returned

### Key Climate Parameters

**Danish climate parameters:**
- `mean_temp` -- Mean temperature
- `mean_wind_speed` -- Mean wind speed
- `mean_wind_dir` -- Mean wind direction
- `mean_cloud_cover` -- Mean cloud cover
- `mean_relative_hum` -- Mean relative humidity
- `acc_precip` -- Accumulated precipitation
- `max_temp_w_date` -- Maximum temperature (with date)
- `min_temp_w_date` -- Minimum temperature (with date)
- `sun_hours` -- Sunshine hours
- `snow_depth` -- Snow depth
- `ice_days` -- Ice days (max temp < 0 C)
- `frost_days` -- Frost days (min temp < 0 C)
- `summer_days` -- Summer days (max temp > 25 C)
- `heat_wave_days` -- Heat wave days
- `cooling_degree_days` -- Cooling degree days
- `heating_degree_days` -- Heating degree days
- `growing_degree_days` -- Growing degree days

**Greenland-specific parameters:**
- `mean_slp` -- Mean sea level pressure
- `max_slp` -- Maximum sea level pressure
- `min_slp` -- Minimum sea level pressure
- `max_wind_speed_10min` -- Maximum 10-minute wind speed

### Station-Specific Properties

Response includes `cloudCoverMethod` (only for Greenland mean_cloud_cover) and `noValuesInCalculation` (number of sub-values used, e.g., hourly values used for daily calculation). Not present for `hour` resolution values.

## Municipality Value Collection (`/collections/municipalityValue/items`)

**Critical:** `municipalityId` requires **0-prefixed** Danish municipality number.

```
# WRONG: municipalityId=147
# CORRECT: municipalityId=0147 (Frederiksberg)
```

Municipality ID reference: [Danish municipality code list](https://danmarksadresser.dk/adressedata/kodelister/kommunekodeliste). Always prefix with `0` to get the 4-digit format.

Response includes `municipalityId` and `municipalityName`.

Current support is limited to the decade 2011-2020 (`timeResolution=10years`):
```
?timeResolution=10years&municipalityId=0580&parameterId=mean_temp
```

## Grid Value Collections (`10kmGridValue`, `20kmGridValue`)

Query by `cellId` for specific grid cells. The naming follows the [Danish national grid](https://da.wikipedia.org/wiki/Det_danske_Kvadratnet):

```
# 10km cell
?cellId=10km_635_54

# 20km cell
?cellId=20km_612_68
```

The 10km grid follows the official Danish "kvadratnet" standard. The 20km grid uses the same naming convention but is not part of the official standard.

Grid collections return a `geometry` as a **polygon** (not a point). Available parameters and time resolutions are more limited than stationValue.

## Country Value Collection (`/collections/countryValue/items`)

Country-wide averages. No `stationId`, `municipalityId`, or `cellId` filter needed.

```
?parameterId=mean_wind_speed
```

## Climate Data Stations vs MetObs Stations

**Climate data stations are not the same as MetObs stations.** They have different:
- Station IDs (though some coincide)
- Parameter lists
- Station lists and documentation

Climate station list: DMI documentation at `/friedata/dokumentation/data/climate-data-stations`
