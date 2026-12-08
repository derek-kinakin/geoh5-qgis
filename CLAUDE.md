# geoh5-qgis

QGIS 4.x plugin for browsing and loading objects from geoh5 (GEOSCIENCE ANALYST) files.
Background research and decisions: `docs/research/geoh5-qgis-plugin-research.md`
(local only: git-ignored, not on GitHub).

General geoh5 format knowledge lives in the geoh5-ai repo
(https://github.com/derek-kinakin/geoh5-ai-skill, local clone
`C:\Users\dkinakin\Dev\geoh5-ai`, skill `skills/geoh5/`). Read it for format
questions; record new format findings there (with evidence), and keep only
QGIS-specific lessons here.

## Key decisions

- Target **QGIS 4.x only** (Qt6/PyQt6). No 3.x compatibility code.
- Initial object types: Points, Curve, Surface, Grid2D.
- Layers are in-memory; geoh5 files stay the source of truth.
- **Runtime reads geoh5 with GDAL's multidimensional API only** (`osgeo.gdal` + numpy,
  both shipped with QGIS). Do not import h5py or geoh5py in `src/`: pip h5py 3.16
  bundles HDF5 2.0 and fails to load inside QGIS (HDF5 1.14.6), and geoh5py's pins
  clash with QGIS's pydantic. geoh5py is a **test-only** dependency for fixtures.
- Classes only where PyQGIS requires them (plugin entry point, Processing provider,
  Browser data items). Reader and layer-building code are plain functions + frozen
  dataclasses.

## Environment and commands

- Dev env: `mamba env create -f environment.yml` → env `geoh5-qgis` (QGIS 4.2.3 from
  conda-forge). Keep the `libabseil=20260526` pin, or `import qgis.core` fails with a
  DLL "procedure could not be found" error.
- Tests: `mamba run -n geoh5-qgis pytest`
- Lint/format: `mamba run -n geoh5-qgis ruff check --fix . && mamba run -n geoh5-qgis ruff format .`
- Run in the real QGIS: set `QGIS_PLUGINPATH` to this repo's `src` folder and start
  QGIS 4.2.3 (standalone or the env's `qgis.exe`), then enable "geoh5 Browser" in the
  Plugin Manager. The plugin package is `src/geoh5_qgis` (entry: `classFactory` in
  `__init__.py`, metadata in `metadata.txt`).
- Tests build fixtures with geoh5py in `tmp_path`. Real-GA-file tests use
  `assets/GeoscienceANALYST_demo_data.geoh5` (`SAMPLE_FILE` in `conftest.py`): Mira's
  Flin Flon demo data plus an added block model ("Geology model"). Open it read-only
  and never write to it from tests.

## GDAL multidim gotchas (geoh5)

- Compound attributes (e.g. Grid2D `Origin`) come back as raw bytes; decode via the
  datatype's components (`reader._read_compound_attr`).
- String datasets (Metadata JSON, Text data) need `MDArray.Read()`, not `ReadAsArray()`.
- Compounds mixing numbers and strings (`Value map`) must be read per field with
  `GetView('["Key"]')` / `GetView('["Value"]')`.
- Float no-data is `1.17549435e-38` (converted to NaN); integer no-data is `-2147483648`.
- GA does not store a channel's trailing no-data values: a `Data` array can be
  shorter than the object's vertex/cell count. `reader.read_channel(..., length)`
  pads it with no-data (`no_data_fill`), as geoh5py does.
- Some files have no `/Objects` group at all (e.g. drillhole-only files).
- GA display settings: the data channel GA shows has `Visible = 1` (one per object).
  `Color map` values are data values with GA's linear/equal-area mapping already
  applied (keys for Referenced/Boolean); some maps have every value equal (spread
  them over the data). The object colour is `<Colour>` (ARGB uint32) in the
  object-level Text data "Visual Parameters". geoh5py 0.13 does not write `Units`.

## QGIS layer gotchas

- Memory vector layers default to EPSG:4326 when the URI has no `crs=`; set an empty
  `QgsCoordinateReferenceSystem()` when the geoh5 object has no CRS.
- Surfaces load as binary PLY mesh files by default (written with numpy) opened with the
  `mdal` provider: real vertex Z, MDAL adds a "Bed Elevation" dataset, other PLY
  properties become vertex/face datasets. Do not use `mesh_memory` (x,y only, no Z,
  datasets cannot be saved, whole mesh stored in the project file). PLY property names
  use non-breaking spaces for spaces (`mesh_dataset_name`). Renderer settings getters
  return copies: set them back after editing. The shown channel's dataset is made
  active and styled from GA's colour map; call
  `setClassificationMinimumMaximum()` *before* `setColorRampShader()`, because it
  re-classifies the current shader from its source ramp (replacing GA's entries,
  and crashing on a shader without a source ramp).
- TIN geometry (`TINZ`) works in memory in 4.2.3 but QGIS cannot save it to GPKG,
  FlatGeobuf, GeoJSON, Shapefile or DXF ("Feature geometry not imported"). A single
  MultiPolygonZ surface can only be coloured by elevation with a per-part data-defined
  expression (@geometry_part_num), ~2.6 s per redraw for 88k triangles, so the vector
  option ("Add Surface as Polygons", part "polygons") is one PolygonZ per triangle with
  z_min/z_max/z_mean fields. For polygons, read profile results with
  `asFeatures(Features3D)`; `distanceToHeightMap()` is NaN and `Profile2D` crashed PyQGIS.
- Rotated rasters are drawn through an on-the-fly north-up warp; test raster placement
  with GDAL on the file, not by sampling the QGIS layer.
- GeoImage image files are HDF5 **opaque** datasets that GDAL multidim cannot open.
  `hdf5_blob.read_blob` reads them via ctypes against the HDF5 library GDAL already
  loaded (requires a thread-safe build; QGIS's is). This is the only direct HDF5 use.
- `QgsMeshLayer3DRenderer` is not exposed to Python in 4.2: the mesh 3D renderer is
  built from XML via `QgsApplication.renderer3DRegistry()` (call `Qgs3D.initialize()`
  outside the desktop app). There is no Python offscreen 3D engine for testing.
- Drillhole groups use concatenated storage (see `drillholes.py` docstring). GA files
  store each hole's desurveyed `Trace`; geoh5py-written files do not, so the plugin
  desurveys those with minimum curvature (stations densified every 50 m, as GA/geoh5py
  do). Interval tables are property groups of type "Interval table"; their first two
  properties are FROM and TO. Channel records in the group's JSON carry `Visible`
  and a braceless `Type ID` into `Types/Data types`; interval channels are built
  with `reader.make_channel` like object data. "Depth table" groups (first
  property DEPTH) load as PointZ layers on the trace; GA also stores the surveys
  as a "Static-Survey" depth table. "Strike & dip" groups only name an existing
  Azimuth/Dip pair and are not loaded.
- Rasters (Grid2D, GeoImage) are files in a per-session temp folder (`tempfiles.py`),
  not /vsimem: GDAL Processing tools run as subprocesses and silently produce nothing
  from /vsimem inputs. Files are deleted on layer removal and plugin unload; folders
  untouched for 7 days are swept at start (another QGIS may be running).
- Vector layers without a 3D renderer are draped on the terrain in 3D views
  (they look flat). Every vector layer gets a rule-based 3D renderer with
  absolute clamping mirroring its 2D style (`styles3d.py`). Never call
  `QgsPoint3DSymbol.setBillboardSymbol()`: PyQGIS 4.2 does not transfer
  ownership, so both sides delete the marker (heap-corruption crash). Edit
  `billboardSymbol()` in place instead.
- Curves with no data load as whole lines (`curve_chains`, split at
  junctions); curves with data load one feature per segment, with numeric
  vertex channels as `<name>_start`/`<name>_end` for interpolated-line styling.
- Grid2D loads one single-band raster per channel (part `channel/<data uid>`);
  by default only the channel GA shows. Restore and the path preprocessor must
  request only the saved channels (`channels=`), or a many-channel grid rewrites
  every GeoTIFF once per saved layer.
- Saved projects: memory vector layers reopen empty and generated sources (/vsimem,
  temp files) are gone. The plugin rebuilds geoh5 layers on `readProject`
  (`restore.py`, matched by `geoh5/path`, `geoh5/uid`, `geoh5/part`), and saves
  generated sources as `geoh5:<file>|<uid>|<part>` tokens (path writer) that are rebuilt
  by a path preprocessor before QGIS's "unavailable layers" check.
