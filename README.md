# DMI Open Data Skills

Skills for the [Danish Meteorological Institute (DMI) Open Data APIs](https://www.dmi.dk/friedata/dokumentation-paa-engelsk) — a collection of reference skills covering all 7 DMI APIs.

Includes: Meteorological Observations, Oceanographic Observations & Tidewater, Lightning Data, Climate Data, Radar Data, Forecast Data (STAC), and Forecast Data (EDR).

## Skills

| Skill | Lines | Covers |
|-------|-------|--------|
| `dmi-open-data-basics` | 178 | Platform foundations: auth, rate limits, pagination, time handling, response formats, OGC standards |
| `dmi-observation-apis` | 289 | MetObs (weather), OceanObs (ocean + tide), Lightning (strikes + sensor data) |
| `dmi-climate-data-api` | 231 | Aggregated climate data: normals, time resolutions, municipality/grid/country values, QC |
| `dmi-radar-forecast-stac-apis` | 238 | Radar imagery (HDF5), forecast models (GRIB), STAC download pattern |
| `dmi-forecast-edr-api` | 304 | Point/area queries, CRS handling, wind rotation, output formats, instances |

---

## Installation

### Claude Code (via Plugin Marketplace)

This repo is structured as a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins). To install:

```bash
# Start Claude Code in your project
claude
```

Inside the Claude Code session:

```
/plugin marketplace add macsatcom/dmi-skills
/plugin install dmi-skills@dmi-open-data
/reload-plugins
```

The skills will be available as namespaced commands:

- `/dmi-skills:dmi-open-data-basics`
- `/dmi-skills:dmi-observation-apis`
- `/dmi-skills:dmi-climate-data-api`
- `/dmi-skills:dmi-radar-forecast-stac-apis`
- `/dmi-skills:dmi-forecast-edr-api`

Claude Code automatically loads skills when relevant based on their descriptions. You can also invoke them directly.

### Claude Code (via plugin-dir)

Clone this repo and use it directly without a marketplace:

```bash
git clone https://github.com/ksn/dmi-skills.git
claude --plugin-dir ./dmi-skills
```

### OpenCode (manual install)

For [opencode](https://opencode.ai), copy the skill directories to `~/.config/opencode/skills/`:

```bash
# Clone the repo
git clone https://github.com/ksn/dmi-skills.git

# Copy individual skills you need
cp -r dmi-skills/plugins/dmi-skills/skills/dmi-open-data-basics ~/.config/opencode/skills/
cp -r dmi-skills/plugins/dmi-skills/skills/dmi-observation-apis ~/.config/opencode/skills/
cp -r dmi-skills/plugins/dmi-skills/skills/dmi-climate-data-api ~/.config/opencode/skills/
cp -r dmi-skills/plugins/dmi-skills/skills/dmi-radar-forecast-stac-apis ~/.config/opencode/skills/
cp -r dmi-skills/plugins/dmi-skills/skills/dmi-forecast-edr-api ~/.config/opencode/skills/
```

OpenCode will discover them automatically on next session startup. The `dmi-open-data-basics` skill should be loaded first as it covers shared platform fundamentals.

## Repository Structure

```
dmi-skills/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace catalog for Claude Code
├── plugins/
│   └── dmi-skills/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       └── skills/
│           ├── dmi-open-data-basics/
│           │   └── SKILL.md
│           ├── dmi-observation-apis/
│           │   └── SKILL.md
│           ├── dmi-climate-data-api/
│           │   └── SKILL.md
│           ├── dmi-radar-forecast-stac-apis/
│           │   └── SKILL.md
│           └── dmi-forecast-edr-api/
│               └── SKILL.md
├── OpenAPI.txt                   # Original reference links
└── README.md                     # This file
```

## Skill Dependencies

The `dmi-open-data-basics` skill covers shared fundamentals (base URLs, auth, pagination, time formatting, response formats). Load it first — the other skills reference these concepts.

## License

MIT — see the [LICENSE](LICENSE) file for details.
