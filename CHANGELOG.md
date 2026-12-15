<!--
Author: Imaad Ullah Khan Yameen
Email: yameenimaad@gmail.com
This code is not for sale.
-->
# Changelog

All notable changes to AtlasA0 are recorded here, newest first.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).
Progress on each feature, including what still needs a real run, is tracked in [`milestone.md`](milestone.md).

## [Unreleased]

## [1.1.1] - 2026-12-15

### Fixed

- GeoTIFF export with `rasterio` installed: the `.tfw` world file was deleted when the georeference was embedded, and a failed embed left a blank TIFF. The embed now goes through a temporary file, and the `.tfw` / `.prj` are written afterwards.
- The test suite now runs on Python 3.10 (`tomli` is used where `tomllib` is missing).

### Added

- Restored the GitHub files lost in a browser upload: CI on Windows, macOS and Linux with Python 3.10 - 3.12, issue forms, pull request template, Dependabot and CODEOWNERS. Also restored `.gitignore` and the executable bit on `launch.sh`.
- README banner, badges, contents, quick start and a regrouped reference; this changelog.

### Removed

- `LICENSE.md`, an exact copy of `LICENSE`.

## [1.1.0] - 2026-11-09

### Added

- Paper sizes A0 to A4 and custom millimetres (`--paper`); the map is drawn A0-proportioned and saved at `dpi × k`, so smaller sheets are exact scaled copies.
- Quick 50 dpi previews (`--preview`, GUI *Preview* button).
- Collision-free placement for receptor names and layer labels (8 positions, then a smaller size).
- Your own raster layers (GeoTIFF): overlay or basemap, colour maps, value range, no-data transparency.
- Choropleth maps from CSV or Excel tables: name matching with aliases and close spellings, quantile / equal / Jenks / manual classes.
- Windows app and installer files (PyInstaller, Inno Setup); not yet built or run.
- Release pack: TERMS, PRIVACY, NOTICE, REVIEW, SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, `pyproject.toml`, `policy.json`, launchers for Windows, macOS and Linux.

### Changed

- Licensed under the PolyForm Noncommercial License 1.0.0.

### Security

- File-name templates allow plain `{field}` only.
- Pillow's image-size limit is restored after the GeoTIFF write.
- A failed georeference embed is logged.

## [1.0.0] - 2026-11-06

The first tagged snapshot, built up over milestones M1 - M17 in [`milestone.md`](milestone.md). (The `v1.0.1` tag points at the same code as 1.1.0.)

### Added

- A0 PNG maps of any Pakistani city, district, province or the whole country from OpenStreetMap, with title block, coordinates, scale bar and attribution; light and dark themes.
- Map types: street, transport, landuse, water, buildings, satellite and topo.
- Georeferenced TIFF (map area only, `.tfw` + `.prj`, optional embedded CRS) in the region's UTM zone.
- Batch runs of mixed levels with a JSON job file, `--skip-existing`, `--dry-run` and a manifest; one failed job never stops a batch.
- Receptors / points of interest: 12 categories and 5 presets, map overlays, and CSV, GeoJSON, Excel and summary exports.
- Map elements: legends, scale bars, north arrows, UTM grid, title, note, logo and free text labels in several styles.
- Your own vector layers (shapefile, GeoJSON, GeoPackage, KML, CSV) with colours, markers, line styles, hatches and labels.
- Configurable draw order, file-name templates, 50 - 500 dpi with size and RAM estimates that learn from real runs.
- Desktop window (Tkinter) with seven tabs, embeddable in a project viewer, and a Python API (`generate_map`, `run_batch`, `find_receptors`, `export_receptors`, `list_districts`).
- Offline test suite, calibration tool, `DESIGN.md` design system and Claude skills.

### Fixed

- Province and country maps full of overlapping names: administrative areas are now filtered to one level, labels avoid each other, and the sheet orientation follows the area's shape (see the README's Troubleshooting section).

[Unreleased]: https://github.com/Danger-Khan/Atlas_A0/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/Danger-Khan/Atlas_A0/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/Danger-Khan/Atlas_A0/releases/tag/v1.1.0
[1.0.0]: https://github.com/Danger-Khan/Atlas_A0/releases/tag/v1.0.0
