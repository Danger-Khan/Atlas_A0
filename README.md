<!--
Author: Imaad Ullah Khan Yameen
Email: yameenimaad@gmail.com
This code is not for sale.
-->
<p align="center">
  <img src="docs/banner.svg" alt="AtlasA0: print-ready and GIS-ready maps of Pakistan from OpenStreetMap" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Danger-Khan/Atlas_A0/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Danger-Khan/Atlas_A0/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="Version 1.1.1" src="https://img.shields.io/badge/version-1.1.1-1F7A8C">
  <img alt="Python 3.10 to 3.12" src="https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-3776ab?logo=python&logoColor=white">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-555555">
  <img alt="Licence: PolyForm Noncommercial 1.0.0" src="https://img.shields.io/badge/licence-PolyForm%20Noncommercial%201.0.0-orange">
  <img alt="Map data: OpenStreetMap, ODbL" src="https://img.shields.io/badge/map%20data-OpenStreetMap%20(ODbL)-7ebc6f?logo=openstreetmap&logoColor=white">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> •
  <a href="#highlights">Highlights</a> •
  <a href="#usage">Usage</a> •
  <a href="#python-api">Python API</a> •
  <a href="#desktop-window-gui">Desktop window</a> •
  <a href="#development">Development</a> •
  <a href="#licence">Licence</a>
</p>

---

## About

**AtlasA0** makes maps of Pakistan (**country, provinces, districts, cities**) from OpenStreetMap for two uses:

1. **GIS work** in ArcMap, QGIS or your own project viewer: georeferenced TIFF, GeoJSON, CSV and Excel.
2. **Physical prints**: A0 (841 × 1189 mm) posters that stay sharp at 200 to 300 dpi, or any paper down to A4.

Everything can be requested in one go: a batch of mixed levels, map types and formats. It runs as a command-line tool, a Python library for your viewer, or a desktop window.

> [!NOTE]
> Boundaries and facilities are as mapped in OpenStreetMap. Coverage of small facilities (BHUs, village schools) varies, so counts are indicative, not an official inventory. Verify boundaries against the Survey of Pakistan for official use.

## Highlights

| Feature | What you get |
| --- | --- |
| 🗺️ **Four levels** | Country, province (Punjab, Sindh, Khyber Pakhtunkhwa, Balochistan, Gilgit-Baltistan, Azad Kashmir, Islamabad), district and city maps |
| 🎨 **Eight map types** | street, transport, landuse, water, buildings, satellite, topo and receptors; light and dark themes |
| 🧭 **GIS-ready output** | PNG poster plus a georeferenced TIFF (`.tif` + `.tfw` + `.prj`) in the region's UTM zone |
| 🏥 **Receptors** | 12 point-of-interest categories (hospitals, schools, water sources, fuel...) as map overlays and as CSV, GeoJSON or Excel |
| 📂 **Your own data** | Shapefile, GeoJSON, GeoPackage, KML, CSV and GeoTIFF layers with full styling |
| 📊 **Choropleth maps** | Shade districts or provinces from a CSV or Excel table |
| 🧩 **Map elements** | Legend, scale bar, north arrow, UTM grid, title, note, logo and free text labels, in several styles |
| 📄 **Paper and quality** | A0 to A4 or custom millimetres, 50 to 500 dpi, quick 50 dpi previews, and size and RAM estimates before you run |
| 🖥️ **Desktop window** | Seven-tab GUI that can also be embedded in your own viewer; Windows installer files included |

## Quick start

```bash
git clone https://github.com/Danger-Khan/Atlas_A0.git
cd Atlas_A0
pip install -e ".[all]"                    # or: pip install -r requirements.txt

atlasa0 Peshawar --preview                 # quick 50 dpi look
atlasa0 Peshawar --format png tiff         # A0 poster + georeferenced TIFF in output/
atlasa0-gui                                # the desktop window
```

Or, with Python installed, double-click `launch.bat` on Windows or run `./launch.sh` on macOS or Linux: both create a private virtual environment on first run and open the window. See [Installation and platforms](#installation-and-platforms).

## Contents

- [Usage](#usage): [command line](#command-line) · [batch files](#batch-file---batch-jobsjson) · [receptors](#receptors-points-of-interest) · [your own layers](#your-own-points-lines-and-polygons) · [rasters](#your-own-raster-layers-geotiff) · [choropleth](#choropleth-maps) · [map elements](#map-elements) · [legends, scales, labels](#legends-north-arrows-scales-and-labels) · [draw order](#draw-order) · [paper sizes](#paper-sizes) · [preview](#preview-first) · [file names](#file-names) · [estimates](#resolution-and-size-estimates) · [outputs](#outputs) · [environment variables](#environment-variables)
- [Python API](#python-api) · [Desktop window (GUI)](#desktop-window-gui)
- [Installation and platforms](#installation-and-platforms) · [Project structure](#project-structure) · [Development](#development)
- [Troubleshooting](#troubleshooting) · [Security](#security) · [Licence](#licence) · [Author](#author)

## Usage

### Command line

Everything can be mixed in one run (`atlasa0` and `python -m atlasa0` are the same):

```bash
python -m atlasa0 --list-types
python -m atlasa0 Peshawar                                  # one city, A0 PNG
python -m atlasa0 Peshawar --type landuse water --format png tiff
python -m atlasa0 --country --format png tiff               # whole Pakistan
python -m atlasa0 --province kpk sindh                      # province overviews
python -m atlasa0 --district Swat Peshawar --in kpk --type satellite --format tiff
python -m atlasa0 --districts-of kpk --dpi 200 --skip-existing
python -m atlasa0 Lahore --country --province kpk --district Swat --in kpk --format png tiff --dry-run
```

> [!TIP]
> Put city names **before** `--province` / `--district`, because those options take several values.

Useful options: `--dpi 200`, `--paper A3`, `--preview`, `--orientation auto|portrait|landscape`, `--theme dark`, `--outdir DIR`, `--skip-existing` (resume), `--dry-run` (count jobs and estimate sizes only), `--manifest files.json`, `--radius-km 10`, `--about`.

### Batch file (`--batch jobs.json`)

```json
[
  {"level": "country", "formats": ["png", "tiff"]},
  {"level": "province", "region": "kpk"},
  {"level": "district", "region": "Swat", "province": "kpk", "types": ["street", "landuse"]},
  {"level": "city", "region": "Peshawar", "types": ["street", "water"], "dpi": 200}
]
```

Anything a job does not set comes from the command-line options. See `examples/jobs.json`.

### Receptors (points of interest)

Overlay hospitals, schools and other receptors on any city or district map, or use the dedicated `receptors` map type:

```bash
python -m atlasa0 --list-poi                                  # categories and presets
python -m atlasa0 Peshawar --type receptors                   # preset: hospitals, clinics, schools, colleges, worship, water
python -m atlasa0 Peshawar --type landuse --poi hospitals schools --poi-labels
python -m atlasa0 --district Swat --in kpk --poi health --poi-data --format png tiff
python -m atlasa0 Peshawar --district Swat --in kpk --poi-only --poi receptors     # data only, no map
```

- **Categories:** hospitals, clinics, pharmacies, schools, colleges, worship, water_sources, markets, police, fire, fuel, industry.
- **Presets:** `receptors`, `health`, `education`, `emergency`, `all`.
- `--poi-data` / `--poi-only` save `*_poi.geojson` (WGS84) and `*_poi.csv` (lon/lat + UTM x/y) for ArcMap/QGIS.
- Choose the file type with `--poi-format`: `csv` (table), `geojson`, `xlsx` (Excel workbook: Receptors + Summary sheets), `summary` (small CSV, one row per category with its count). Default is csv + geojson; you can list several, e.g. `--poi-format csv xlsx summary`.
- CSV columns: category, name, lon, lat, x_utm, y_utm (UTF-8 with BOM, so Urdu/Pashto names open correctly in Excel).
- POI maps are for cities and districts. Province and country maps ignore `--poi`.

### Your own points, lines and polygons

Add any number of layers on top of the map: shapefile (`.shp`), GeoJSON, GeoPackage, KML, GML, or a CSV with lon/lat columns.

```bash
python -m atlasa0 Peshawar --layer "sites.shp;name=Proposed sites;color=#d62728;alpha=0.8;marker=triangle;size_mm=8;label_field=NAME" \
                           --layer "canal.geojson;color=#1f77b4;line_style=dashed;width_mm=1.2" \
                           --layer "zones.shp;color=#2ca02c;alpha=0.35;hatch=diagonal;fit=1"
```

| Option | Meaning |
|---|---|
| `color`, `edge_color` | fill / point / line colour and outline colour (`#rrggbb` or a colour name) |
| `alpha` | transparency: 0 = invisible ... 1 = solid (default: polygons 0.4, points and lines 1) |
| `marker` | circle, square, triangle, triangle down, diamond, star, plus, cross, pentagon, hexagon, ring, hollow square, hollow triangle, dot |
| `size_mm`, `width_mm`, `edge_width_mm` | marker size, line width, outline width in **millimetres on the printed sheet** |
| `line_style` | solid, dashed, dotted, dash-dot |
| `hatch` | none, diagonal, reverse diagonal, cross-hatch, dots, grid, horizontal, vertical |
| `label_field`, `label_size`, `label_halo` | write an attribute next to each feature |
| `name`, `legend` | legend text, and whether to list the layer |
| `fit` | include the layer when choosing the map extent |
| `crs`, `x_col`, `y_col` | for files without a CRS (default EPSG:4326) and CSV column names (auto-detected: lon/lat/x/y...) |

Layers are drawn in the order given (last on top), in the map's UTM zone, so they line up with the base map and the GeoTIFF. `python -m atlasa0 --list-styles` lists all styles. Python: `generate_map(..., layers=[{...}])`; batch JSON: `"layers": [...]` per job.

### Your own raster layers (GeoTIFF)

Add a `.tif` / `.tiff` in the *Your data* tab (or `--layer`, API, batch): NDVI, land cover, elevation, hillshade, a satellite composite.

```bash
--layer "ndvi.tif;name=NDVI 2025;cmap=RdYlGn;vmin=0;vmax=0.8;alpha=0.8"
--layer "hillshade.tif;cmap=gray;placement=basemap"
```

- 1 band: coloured with `cmap` (default viridis) between `vmin` and `vmax` (default: 2nd-98th percentile of the visible area); 3-4 bands: shown as a colour picture. No-data cells are transparent. `alpha` is the opacity.
- `placement=overlay` (default) sits in the *Your layers* step of the draw order; `basemap` goes under land use, water and roads, so a hillshade or imagery shows through a street map.
- `resample=nearest` for classes (land cover), `bilinear` (default) or `cubic` for continuous values. `band=2` picks another band. Any coordinate system works: only the part under the map is read and re-projected to the map's UTM zone.
- Needs `pip install rasterio`. A GeoTIFF without a coordinate system is refused with a clear message. The legend shows the layer name and its value range.

### Choropleth maps

On a **province map** the districts, and on the **country map** the provinces, are coloured from a table.

```bash
python -m atlasa0 --province kpk --choropleth "population.csv;name_col=District;value_col=Population;classes=5;palette=YlOrRd;title=Population (2023);show_values=1"
```

GUI: *Choropleth* box at the bottom of the *Your data* tab. Python / batch: `layout={"choropleth": {"file": "population.csv", "value_col": "Population"}}`.

- Table: CSV or Excel (.xlsx), one column of names and one of numbers (columns are found automatically if you do not name them; thousands separators and `%` are fine).
- Names are matched ignoring case, accents, punctuation, word order and words like "District"; short forms such as D.I. Khan, DG Khan, KPK, ICT, AJK, GB work, and close spellings are accepted. The log lists table rows that matched nothing and map areas that have no row (drawn as "no data"), so check it once per table.
- Class limits: `scheme=quantile` (default, same number of areas per class), `equal`, `natural` (Jenks) or `manual` with `breaks=10;50;100`; `classes` 2-9. `palette` is any matplotlib colour map (YlOrRd, Blues, Greens, viridis, cividis...) or colours like `#fee8c8,#e34a33`; `reverse=1` flips it.
- The legend shows the heading (default: the value column) and one entry per class. Choropleths are ignored (with a message) on city and district maps.

### Map elements

Legends, scale bar, north arrow, grid, title, note and logo:

```bash
python -m atlasa0 Peshawar --elements title legend scale north grid credit \
    --legend-item "Proposed site=#d62728" "Canal=#1f77b4" --legend-pos center right \
    --title "Peshawar - site selection" --subtitle "PCSIR" --note "Draft - for discussion" --logo logo.png --grid-km 5
```

`--list-elements` shows them; default: title legend scale north credit (the grid is opt-in). The scale bar shows 0/half/full km and the print scale (e.g. 1:17,000 at A0).
Python: `generate_map("Peshawar", layout={"elements": ["scale","north"], "legend_items": [["Site","#d62728"]]})`; in batch JSON put the same dict under `"layout"`.
The georeferenced TIFF stays clean (no legend/scale/north/grid) unless `--tiff-furniture`.

### Legends, north arrows, scales and labels

```bash
python -m atlasa0 Peshawar --legend-style horizontal --legend-pos "lower center" --legend-title "Key" \
    --north-style compass --north-pos "upper right" --north-size 1.5 \
    --scale-style double --scale-units km --scale-pos "lower left" --scale-divisions 6 \
    --text-label "Hayatabad@71.43,33.98;size=50;bold=1;box=1" --text-label "Canal@71.5,34.0;rotation=30;color=#1f77b4"
```

- **Legend** styles: box, compact, minimal, horizontal; any of 8 positions; own heading and columns; your layers and `--legend-item` entries are listed.
- **North arrow** styles: arrow, classic, compass, circle; any corner; size factor.
- **Scale** styles: bar, line, double (km + miles), ratio (text only, 1:N); units km / mi / m; any corner; 1-10 segments.
- **Labels**: free text at lon/lat with size, colour, bold, italic, halo or box, rotation. Labels outside the map are skipped with a message.
- Two elements cannot share a position (you get a clear error); the receptor legend automatically takes a free slot.

**Label placement.** Receptor names and the names of your own layers (*label from attribute*) are placed together without overlapping each other or covering other markers. For each label AtlasA0 tries 8 spots around its point (above, right, left, below, diagonals), then a slightly smaller size, and drops the label only if nothing fits (the log says how many were left out: zoom in, lower the label size, or print larger). District and province names use the same idea. Your free text labels stay exactly where you put them.

### Draw order

Everything on the map belongs to one of these groups, printed bottom → top in this order by default:

| # | Group | What it contains |
|---|---|---|
| 1 | `basemap` | Satellite / topo image |
| 2 | `landuse` | Land fill, parks, land use, province colours |
| 3 | `buildings` | Building footprints |
| 4 | `water` | Water areas, rivers, canals |
| 5 | `boundaries` | District / province boundary lines |
| 6 | `roads` | Roads and railways |
| 7 | `grid` | UTM grid lines |
| 8 | `mask` | Blank area outside a district + its outline |
| 9 | `your_data` | Your layers (shapefile, GeoJSON, CSV...) |
| 10 | `receptors` | Receptor / point-of-interest markers |
| 11 | `labels` | Names (districts, receptors, your layer labels and text labels) |

Title, legend, scale bar, north arrow and note are always above all of these.

- **GUI:** tab *6 Styles & labels* → *Draw order*. The list is shown **top first** with numbers, "(top)" and "(bottom)"; *Move up (more on top)*, *Move down*, *Default order*. The run log prints the order used.
- **Your layers:** tab *3 Your data* is also shown top first and numbered; *Move up* brings a layer forward. All your layers sit together at the `your_data` step.
- **CLI:** `--draw-order "landuse,boundaries,roads,water"` (bottom → top). Groups you leave out keep their default place. Python / batch JSON: `layout={"draw_order": [...]}`.
- Typical changes: rivers over roads → move `water` above `roads`; your polygons under the roads → move `your_data` below `roads` (and lower their opacity).

### Paper sizes

`--paper A3` (also A0, A1, A2, A4, or millimetres such as `--paper 500x700`); GUI: *Paper* box in tab 2; Python/batch: `layout={"paper": "A3"}`.

- `--dpi` is the **real print resolution on that paper**: A3 at 300 dpi gives 3508 × 4961 px; A0 at 300 dpi gives 9933 × 14043 px. The estimates, file names (`peshawar_A3_300dpi.png`), the scale bar text ("Scale 1:25,000 when printed at A3") and the dpi stored inside the PNG/TIFF all follow the paper.
- The map is drawn once as an A0-proportioned figure and saved at `dpi × (paper short side / 841 mm)`, so a smaller sheet is an exact scaled copy (same layout, same label placement). Text and line widths shrink with the paper: on A4 the title is about a quarter of its A0 size. Use A3 or larger for maps with many labels.
- Custom sizes: 100-3000 mm per side, any proportions (`--paper 600x900`); the map area adapts to the shape.
- `--orientation auto` (default) picks landscape for wide areas and portrait for tall areas such as Khyber Pakhtunkhwa; `--landscape` still works.

### Preview first

`--preview` (CLI), the **Preview** button next to *Make maps* (GUI), or `generate_map(..., preview=True)`: a quick look at 50 dpi, PNG only, no receptor files, named `..._preview.png`, always redone (never skipped), and it opens by itself in the GUI. It ignores `--dpi`, `--format` and `--skip-existing`, and does not change the size estimates. The OpenStreetMap download and the drawing still happen, but downloads are cached, so the real run that follows is faster.

### File names

By default files get automatic names (`peshawar_A0_300dpi.png`). To choose your own, use a template:

```bash
python -m atlasa0 Peshawar Lahore --name "Map_{region}_{date}"      # -> Map_peshawar_2026-11-06.png, Map_lahore_2026-11-06.png
```

Fields: `{region} {level} {type} {province} {dpi} {date}`. No extension (`.png` / `.tif` is added). Spaces become `_` and characters Windows forbids are removed. Several maps in one run need `{region}` (and `{type}` for several map types) or AtlasA0 refuses, so files can never overwrite each other. Python: `generate_map(..., filename="Map_{region}")`; batch JSON: `"filename": "..."` per job.

### Resolution and size estimates

DPI goes from 50 to 500 (`--dpi 500`; GUI: slider in tab 2 with quick buttons 100-500). Before running, the GUI and `--dry-run` show pixels, RAM, OpenStreetMap download and total file size.

- First estimates are rough guesses; after each real run AtlasA0 records the real file sizes and the MB added to the OSM cache in `~/.atlasa0_stats.json` (or `$ATLASA0_STATS`), and later estimates say "measured on your PC".
- Line maps grow about as dpi^1.4 (a dense synthetic A0 line map measured 6 / 28 / 55 MB PNG at 100 / 300 / 500 dpi); satellite and topo maps grow with the pixel count.
- RAM: saving the PNG measured 1.6 GB at 500 dpi on that synthetic map; GeoTIFF adds image copies. The estimate adds about 1.5 GB for OSM data; building footprints of a big district can need more.
- Downloads are counted per map; places already in the cache download almost nothing.

### Outputs

| File | What it is |
| --- | --- |
| `*.png` | Full poster with title, coordinates, scale bar and attribution |
| `*.tif` + `*.tfw` + `*.prj` | Map area only, georeferenced (UTM zone of the region, metres; country map UTM 42N). With `rasterio` installed the georeference is also embedded in the TIFF. Add the `.tif` in ArcMap/QGIS and keep the three files together |
| `*_poi.csv`, `*_poi.geojson`, `*.xlsx` | Receptor tables and points (see [Receptors](#receptors-points-of-interest)) |

### Environment variables

`ATLASA0_OUTDIR`, `ATLASA0_DPI`, `ATLASA0_THEME` (defaults for the flags), `ATLASA0_CACHE` (OSM cache folder), `ATLASA0_STATS` (size statistics file), `ATLASA0_LIVE=1` (live tests).

## Python API

Use AtlasA0 from your own project viewer or web backend:

```python
from atlasa0 import generate_map, run_batch, list_districts, find_receptors, export_receptors

list_districts("kpk")
generate_map("Swat", level="district", province="kpk", map_type="landuse",
             formats=("png", "tiff"), outdir="static/maps")
generate_map(level="country", formats=("png", "tiff"), outdir="static/maps")
result = run_batch(jobs, outdir="static/maps", skip_existing=True, formats=("png", "tiff"))
# result = {"files": [{path, format, level, region, map_type, skipped}], "failed": [...]}

generate_map("Peshawar", map_type="receptors", pois=["hospitals", "schools"], poi_data=True)
r = find_receptors("Swat", level="district", province="kpk", pois="receptors")   # data only
r["counts"]   # {"hospitals": 12, "schools": 640, ...}
r["table"]    # pandas DataFrame: category, name, lon, lat
export_receptors("Swat", "district", "kpk", "receptors", outdir="static/data")  # GeoJSON + CSV
```

An A0 map at 300 dpi takes minutes: run it as a background job and cache the output; use `dpi=100` or `preview=True` for on-screen previews.

## Desktop window (GUI)

```bash
python -m atlasa0 --gui          # or: python run_gui.py, atlasa0-gui, launch.bat, ./launch.sh
```

Seven tabs: **1 Where** (country / provinces / cities / districts), **2 Map** (types, formats, paper, quality, theme, sheet), **3 Your data** (add, edit, remove and reorder layers with a live style preview; choropleth), **4 Receptors**, **5 Elements** (legend, scale, north, grid, title, note, logo), **6 Styles & labels** (styles, text labels, draw order) and **7 Settings** (file names with a live example, output folder, skip existing, remember choices, open the folder when finished, save/load settings, reset to defaults, export as a batch file).

Below the tabs: the estimate (pixels, RAM, download, file size), progress bar, log, list of produced files (double-click to open), **Preview**, **Make maps** and Cancel. Quality presets: Preview 100 dpi (fast), Draft 200, Print 300. Settings are remembered in `~/.atlasa0_preset.json`. Icons are PNG files in `atlasa0/assets/icons`, drawn by `python tools/make_icons.py`.

**Embed it in your viewer:** `AtlasPanel(parent, on_files=viewer.load_layers)`. `on_files` receives the new files (GeoTIFF/GeoJSON), so the viewer can add them as layers. See `examples/embed_in_viewer.py` (also a PyQt/PySide sketch).

## Installation and platforms

Windows, macOS and Linux with Python 3.10 to 3.12. CI runs the tests on all three systems.

| System | Start the window | Command line |
|---|---|---|
| Windows | double-click `launch.bat` (or the installer, below) | `.venv\Scripts\python -m atlasa0 --help` |
| macOS / Linux | `./launch.sh` | `.venv/bin/python -m atlasa0 --help` |
| Any | `pip install -e ".[all]"` then `atlasa0-gui` | `atlasa0 --help` |

Optional extras: `[satellite]` (contextily), `[raster]` (rasterio), `[excel]` (openpyxl), `[dev]` (tests). `requirements.txt` installs all of them. Python needs Tk for the window (Linux: `sudo apt install python3-tk`).

**Windows app and installer.** `installer/` builds `AtlasA0.exe` (PyInstaller) and `AtlasA0-Setup-<version>.exe` (Inno Setup; shows the licence, needs no administrator rights). On a Windows PC with Python run `installer\build_windows.bat`; see `installer/README.md`. The installer files are written and statically tested but have **not been built or run yet**, so test the result before giving it to anyone. The installed app saves maps in `Documents\AtlasA0\output` and the OSM cache in `%LOCALAPPDATA%\AtlasA0\cache` instead of the read-only Program Files folder.

## Project structure

```text
Atlas_A0/
├── atlasa0/
│   ├── config.py        settings only: themes, map types, provinces, receptor categories, file names
│   ├── osm.py           the ONLY module that touches the network: boundaries, features, roads, POIs, cache
│   ├── render.py        drawing: city/district (all map types), province and country maps
│   ├── overview.py      province/country helpers: admin-level filter, label placement
│   ├── furniture.py     map elements: title, legend, scale, north arrow, grid, labels, note, logo, credit
│   ├── layers.py        your vector layers: read, style and draw
│   ├── rasters.py       your GeoTIFF layers
│   ├── choropleth.py    district/province shading from a table
│   ├── export.py        PNG, georeferenced TIFF (+ .tfw/.prj), receptor files
│   ├── estimates.py     pixels, RAM, download and file-size estimates
│   ├── api.py           generate_map, run_batch, find_receptors, export_receptors, list_districts
│   ├── cli.py           command line: flags -> jobs -> run_batch
│   ├── runtime.py       progress messages, cancel, background runner
│   ├── gui_core.py      GUI logic (no toolkit imports)
│   ├── gui_tk.py        Tkinter window and embeddable panel
│   └── assets/icons/    GUI icons
├── tests/               offline test suite (+ live OSM tests, opt-in)
├── tools/               calibrate.py (layout and GeoTIFF checks), make_icons.py
├── examples/            jobs.json, embed_in_viewer.py
├── installer/           PyInstaller spec, Inno Setup script, build script
├── skills/              Claude skills: atlasa0-maps, atlasa0-receptors, atlasa0-qa, design-md
├── docs/                README banner
├── launch.bat, launch.sh, run_gui.py
└── pyproject.toml, requirements.txt, requirements-dev.txt
```

Dependency direction: `cli → api → render → osm/export → config`; nothing imports upward. Maps are drawn in the region's UTM zone (country: EPSG:32642), so TIFF pixels are square and the world file is correct. Details: [`architecture.md`](architecture.md).

## Development

### Tests and calibration

```bash
pip install -r requirements-dev.txt
python -m pytest                                  # offline suite, about 380 tests
python -m unittest discover -s skills/design-md/tests
python tools/calibrate.py                         # A0 pixel sizes, scale bars, marker sizes, tile zoom, map fill, TIFF pixel check
ATLASA0_LIVE=1 python -m pytest tests/test_live.py -v -s   # real OSM downloads, small area, low dpi (needs internet)
```

Offline tests use stand-ins for osmnx, geopandas and shapely when they are not installed; the live tests are the only ones that touch OpenStreetMap. GitHub Actions runs the offline tests, the design-skill tests, the calibration table and a dry run on Ubuntu, Windows and macOS with Python 3.10, 3.11 and 3.12 on every push and pull request.

### Design system and skills

`DESIGN.md` names every colour, font and spacing step AtlasA0 uses (GUI, map themes, land use, receptors, province tints); `tests/test_design_sync.py` fails if code and `DESIGN.md` drift apart. `skills/` holds four Claude skills (atlasa0-maps, atlasa0-receptors, atlasa0-qa, design-md) that describe the tools, variables and procedure for each job. AI coding agents: read [`agent.md`](agent.md) first.

### Documents

| File | What it is |
|---|---|
| [`requirements.md`](requirements.md), [`architecture.md`](architecture.md), [`milestone.md`](milestone.md) | What it must do, how it is built, what is done and next |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes per version |
| [`DESIGN.md`](DESIGN.md), [`agent.md`](agent.md) | Design rules; notes for AI agents |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), `.github/` | Rules for contributors, CI, issue and PR templates, Dependabot |
| [`SECURITY.md`](SECURITY.md), [`REVIEW.md`](REVIEW.md) | How to report problems; security and release review |
| [`LICENSE`](LICENSE), [`NOTICE`](NOTICE), [`TERMS.md`](TERMS.md), [`PRIVACY.md`](PRIVACY.md), `policy.json` | Licence, notices, terms, privacy policy, machine-readable policy |

Every source and document file starts with the author line; a test checks it. See [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## Troubleshooting

**OpenStreetMap requests fail or come back empty.** OSM servers are sometimes busy. Failed requests are logged, and province/country maps log their counts ("36 districts, 2400 highway segments, 0 river features") with a warning when rivers are missing. Run again: the cache keeps what already downloaded.

**A district name is missing on a province map.** It was left out for lack of room; the log lists such names. Print larger or use a bigger paper size.

<details>
<summary><b>Fixed in November 2026: province map full of overlapping names (Khyber Pakhtunkhwa)</b></summary>

**What went wrong.** The first real KP province map showed hundreds of jumbled labels ("... Tehsil", "... Division", "... District" on top of each other), the map used only half of a landscape sheet, and no rivers were visible.

**Why.**
1. *Wrong OSM query.* The code asked osmnx for `{"boundary": "administrative", "admin_level": "6"}`. osmnx returns features matching **any** of the tags, not all of them, so every administrative area came back: divisions (level 5), districts (6), tehsils (7) and more. The same mistake affected the district list (GUI / `--districts-of`) and the provinces on the country map (`admin_level 4`).
2. *No label collision check.* Every name was written at 26 pt in the middle of its area, so small districts around Peshawar overlapped even with correct data.
3. *Orientation.* KP is taller than wide; on a landscape sheet half the paper is empty.
4. *Silent failures.* A failed OSM request (e.g. rivers for a whole province on a busy server) returned an empty result with no message.

**Fix.**
1. Only `admin_level` is requested and the result is filtered to exactly that level (`osm.admin_areas`, `overview.filter_admin`); names containing "Tehsil", "Division" or "Union Council" are dropped at district level as a safety net. The log says how many features were ignored, and the download is much smaller.
2. District names are placed biggest-area first, without the word "District", wrapped onto two lines or made smaller when they collide, and left out only if there is still no room (`overview.place_labels`). Country-map province names use the same placement.
3. `--orientation auto|portrait|landscape` (GUI: *Sheet* in tab 2), with **auto** as the default.
4. Failed OSM requests are logged, province/country maps log counts, and rivers are drawn thicker and above the district lines.

</details>

## Security

See [SECURITY.md](SECURITY.md): supported versions (current: 1.1.x), how to report a vulnerability privately by email, response times and scope. AtlasA0 runs on your own computer, opens no network ports, has no accounts and sends no telemetry. `policy.json` is the same policy in machine-readable form; `tests/test_policy.py` keeps it in step with the code and SECURITY.md.

## Licence

AtlasA0 is licensed under the **PolyForm Noncommercial License 1.0.0** (full text in [`LICENSE`](LICENSE)). This code is **not for sale**. You may use, study, change and share it for personal, educational, research, charity and government purposes. You may **not** use it for commercial purposes (selling it, selling maps made with it, paid services or products) without a separate written licence from the author: yameenimaad@gmail.com. Keep the `Required Notice:` lines from `LICENSE` and the [`NOTICE`](NOTICE) file when you copy it. This is not legal advice; for a commercial deal or a dispute, talk to a lawyer.

**Data credits:** map data © OpenStreetMap contributors, ODbL 1.0. Satellite: Esri World Imagery. Topo: OpenTopoMap (CC-BY-SA). Every map carries the required attribution.

## Author

**Engr. Imaad Ullah Khan Yameen** · yameenimaad@gmail.com · [GitHub](https://github.com/Danger-Khan) · [LinkedIn](https://www.linkedin.com/in/imaad-ullah-khan-yameen/)

`python -m atlasa0 --about` prints the version, author and licence.
