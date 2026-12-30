# WhiteboxTools Cookbook — inspect terrain and hydrology processing tools

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **WhiteboxTools cookbook** for terrain, hydrology, and LiDAR analysis from the command line. Patterns are drawn from the ZQM fleet's WhiteboxTools 2.4.0 installs on all three Windows nodes (as of Oct 2026; verify against the current fleet). It is intended for Geospatial engineers who want a fast, dependency-light CLI for terrain work. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Geospatial engineers who want a fast, dependency-light CLI for terrain work.

## Status

**Status:** Active, public. Four example patterns are present. CI checks Python/shell syntax, validates the synthetic LAS fixture, and checks the generated hydrology outlet shapefile's binary structure and expected point coordinates. It does not execute WhiteboxTools terrain, hydrology, or LiDAR algorithms; those outputs still require validation against the fleet WhiteboxTools 2.4.0 binary.

**What this repository is:** WhiteboxTools patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- WhiteboxTools 2.4.0 (fleet record: Node-1 extract dir `C:\WhiteboxTools`; confirm the path on Node-3/Node-4 at validation)
- A DEM and, for the LiDAR pass, a sample LAS file (both generated synthetically by the patterns)
- Bash (on fleet Windows nodes, the same commands run in PowerShell with the fleet binary path; set `WHITEBOX_TOOLS_BIN` consistently for all runners)

## Quickstart

Pattern 01 is a CLI-inspection smoke test, not a terrain-processing workflow. With WhiteboxTools 2.4.0 (or a compatible build) installed, run:

```bash
bash examples/01-cli-basics/run.sh
```

The script requests the tool version, available-tool help, and Slope parameter help; it does not execute Slope or any terrain/LiDAR algorithm. The documented CLI spellings still require confirmation against the target fleet binary, so inspect the output rather than assuming all installations expose identical tools. For a saved inventory, run `bash examples/01-cli-basics/inspect-cli.sh build/whitebox-tools.txt`. Remove the generated `build/` artifact when finished. CI does not install WhiteboxTools or validate its live CLI behavior.

## Examples / Patterns

### Patterns

| # | Example | What it demonstrates | Status |
|---|---------|----------------------|--------|
| 01 | [examples/01-cli-basics](examples/01-cli-basics) | Running WhiteboxTools commands and reading tool help | Code + static contract; live CLI pending |
| 02 | [examples/02-terrain](examples/02-terrain) | Slope, hillshade, and roughness from a DEM | Synthetic fixture; runtime pending |
| 03 | [examples/03-hydro](examples/03-hydro) | Depression filling, flow direction, and watershed extraction | Outlet fixture added; runtime pending |
| 04 | [examples/04-lidar-tools](examples/04-lidar-tools) | LiDAR point-cloud tools: filtering, gridding, and ground classification | Written (design-only) |

### Repository layout

```text
whitebox-cookbook/
├── examples/
│   ├── 01-cli-basics/
│   ├── 02-terrain/
│   ├── 03-hydro/
│   └── 04-lidar-tools/
├── README.md
└── LICENSE
```

## Validation

### Validation

CI compiles Python, runs example contracts, validates the synthetic LAS fixture, checks the generated hydrology outlet shapefile's binary structure/expected point coordinates, and checks shell syntax. It does not execute WhiteboxTools terrain, hydrology, or LiDAR algorithms. Those outputs still require a run against the fleet WhiteboxTools 2.4.0 binary, with tool parameters and expected values recorded. Static fixture checks do not prove algorithm correctness.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The synthetic LAS and hydrology outlet fixtures are test artifacts; confirm their CRS metadata directly before using them in a spatial workflow. The README does not establish one repository-wide CRS for DEM or LAS inputs. Record each source's horizontal CRS, vertical datum/units, grid resolution, axis order, nodata behavior, and output CRS. Select projections appropriate to the study area and analysis; do not interpret unprojected degrees as metres or assume that a tool preserves CRS without checking its output metadata.

## Data provenance and licensing

### Data provenance and licensing

The patterns generate synthetic DEM/LAS fixtures and a synthetic hydrology outlet point for structural tests; these are not authoritative elevation, LiDAR, or hydrologic observations. The LiDAR tools pattern is explicitly design-only. For real inputs, retain provider/source, acquisition date, license, point classification, CRS/vertical datum, resolution, and processing lineage. Repository code is MIT-licensed; WhiteboxTools and source datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

CI checks fixture structure but does not benchmark WhiteboxTools algorithms, large DEM processing, memory use, parallel execution, LiDAR point throughput, or hydrologic accuracy. The small synthetic fixtures are not representative production workloads. Measure runtime and validate outputs against independent reference data before selecting algorithms or making capacity/accuracy claims.

## Security

### Security

Treat DEM/LAS paths, output locations, and command-line parameters as untrusted. Run scripts in isolated working directories and avoid overwriting source data. Keep credentials and private data paths out of committed files and logs; inspect point-cloud and terrain outputs for sensitive infrastructure or location information before sharing. Current checks do not establish runtime sandboxing or access control.

## Relationships

### Relationships

- **Related terrain/hydrology methods:** [GRASS cookbook](https://github.com/ZQM-Computing/grass-cookbook) and [SAGA cookbook](https://github.com/ZQM-Computing/saga-cookbook) document adjacent analytical toolchains; neither is a runtime dependency.
- **Point-cloud pipelines:** [PDAL cookbook](https://github.com/ZQM-Computing/pdal-cookbook) covers point-cloud translation and database-ingest patterns.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [grass-cookbook](https://github.com/ZQM-Computing/grass-cookbook) — Geoscientific analysis, terrain, and watershed modeling
- [pdal-cookbook](https://github.com/ZQM-Computing/pdal-cookbook) — Point-cloud pipelines, translation, and pgPointCloud ingest
- [saga-cookbook](https://github.com/ZQM-Computing/saga-cookbook) — Terrain analysis and geoscientific modeling from the command line

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented target is WhiteboxTools 2.4.0; the fleet record identifies a Node-1 extract directory at `C:\\WhiteboxTools`, while paths on Node-3/Node-4 remain to confirm. Python 3.11 is used for static/contract CI. Revalidate CLI options and algorithm outputs against the exact Windows binary before promoting patterns beyond design stage.

### Roadmap

- Code pass: all four example directories exist; the CLI-inspection script has a static contract.
- Validation pass (gate 3): run each pattern against the fleet WhiteboxTools 2.4.0 binary; confirm CLI flag spellings, tool parameter names, and all stated expected values.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
