# Zidro Inventor MCP — Complete Tool Reference (25 Tools)

All 25 tools are exposed over local Streamable HTTP MCP at `http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>` by **Zidro Solutions PRO** inside **Autodesk® Inventor® 2026 & 2027 (64-bit)**.

Parameters marked with **`*`** are required.

---

## 1. Connection, Planning & Execution Control

### `zidro_ping`
Instant zero-queue health check (Fast Lane): verifies live MCP connectivity to Autodesk Inventor and returns server version, port, `executionMode`, active sessions, and queue depth.
- **Parameters:** *(none)*

### `zidro_get_status`
Returns Inventor version, active document info, all open documents, Zidro PRO license status, current theme/language, and active Rewind/plan status.
- **Parameters:** *(none)*

### `zidro_plan_tasks`
Publishes or updates a live engineering checklist in Inventor's AI Manager and optionally triggers the Smart Plan Gate (`Start in Inventor` vs `Start in Background`).
- **Parameters:** `title` (string), `tasks` (array), `await_approval` (boolean), `wait_approval` (boolean), `start` (string), `complete` (string), `fail` (string), `finish` (boolean), `auto_commit` (boolean)

### `zidro_set_execution_mode`
Queries or requests switching between `'background'` (isolated invisible Background Inventor) and `'foreground'` mode. User-selected mode in Inventor AI Manager cannot be silently overridden mid-task.
- **Parameters:** `mode*` (string), `close_background_docs` (boolean)

### `zidro_get_guide`
Returns copy-pasteable Zidro engineering cookbooks and exact API/helper/JSON schemas.
- **Parameters:** `topic*` (string — `ilogic` | `zpart` | `drawings` | `assembly` | `all`)

---

## 2. Inspection, Diagnostics & Visual Verification

### `inventor_inspect_model`
Reads exact engineering facts from the active (or targeted) Inventor document without writing VB scripts.
- **Parameters:** `document` (string), `mode` (string — `overview`, `features`, `sketches`, `sketch_health`, `parameters`, `iproperties`, `holes`, `assembly_tree`, `constraints`, `occurrences_detailed`), `feature_name` (string)

### `inventor_inspect_api`
Queries live `.NET` reflection over `Autodesk.Inventor.Interop.dll`, lists installed Material/Appearance asset names, or searches Inventor's native Thread Table (ISO Metric, Trapezoidal, UNC/UNF, Pipe).
- **Parameters:** `query` (string), `asset_filter` (string), `thread_filter` (string)

### `inventor_check_interference`
Runs Autodesk Inventor's native 3D interference/collision analysis on an Assembly (`.iam`) and returns colliding occurrence pairs, overlap volumes (mm³), and centroids (mm).
- **Parameters:** `document` (string), `set1` (array), `set2` (array), `min_volume_mm3` (number), `ignore_threaded` (boolean)

### `zidro_capture_screenshot`
Captures a high-resolution PNG screenshot of the Inventor 3D/2D viewport or window. Supports custom camera orientation, Z-up models (`up_axis`), explicit `eye_mm`/`target_mm`, drawing view crops, and sheet region zooms.
- **Parameters:** `target*` (string), `document` (string), `camera` (string), `up_axis` (string/array), `eye_mm` (array), `target_mm` (array), `center_mm` (array), `fit` (boolean), `zoom_factor` (number), `crop_view` (string), `region_sheet_mm` (array), `width` (integer), `height` (integer), `save_path` (string), `return_image` (boolean)

### `zidro_record`
Records Autodesk Inventor directly to H.264 `.mp4` using native Windows Media Foundation (supports real-time viewport recording or deterministic frame-by-frame animation capture).
- **Parameters:** `action*` (string — `start` | `stop` | `status` | `add_frame`), `path` (string), `target` (string), `mode` (string), `fps` (integer), `bitrate_mbps` (integer), `hide_hud` (boolean), `image_path` (string), `repeat_frames` (integer), `wait_for_queue` (boolean)

---

## 3. Document & Model Automation

### `inventor_new_document`
Creates a brand-new Inventor document (`part`, `assembly`, or `drawing`) from metric templates and optionally saves it to `path` in one call.
- **Parameters:** `type*` (string), `path` (string)

### `inventor_open_document`
Opens an Autodesk Inventor document (`.ipt`, `.iam`, `.idw`, `.dwg`) by absolute file path.
- **Parameters:** `path*` (string), `visible` (boolean)

### `inventor_save_or_close`
Saves, saves-as, closes a document, or safely saves dirty documents modified during the current AI session (always skipping library/read-only files).
- **Parameters:** `action*` (string), `document` (string), `path` (string), `skip_save` (boolean), `include_all_open` (boolean)

### `inventor_set_parameter`
Fast direct update of a single model or user parameter expression in `.ipt`/`.iam` plus model rebuild — zero VB compilation overhead.
- **Parameters:** `name*` (string), `expression*` (string), `document` (string), `update` (boolean)

### `inventor_model_actions`
Fast assembly/part tree and viewport actions without writing iLogic: `find_parts`, `audit_model`, `select`, `highlight`, `zoom`, `clear`, `hide`, `show`, `isolate`, `show_all`, `suppress`, `unsuppress`.
- **Parameters:** `action*` (string), `document` (string), `query` (string), `targets` (array)

### `inventor_run_ilogic`
Executes VB.NET / iLogic code for 3D modeling and assembly constraints inside an undoable Inventor transaction with automatic semantic MODEL DIFF (and optional synchronized `.mp4` animation recording).
- **Parameters:** `code*` (string), `document` (string), `commit` (boolean), `skip_diff` (boolean), `record_path` (string), `record_target` (string), `record_fps` (integer), `record_bitrate_mbps` (integer), `record_hide_hud` (boolean)

---

## 4. Standard Parts & Read-Only Company Libraries

### `inventor_content_center`
Searches and places genuine standard parts (ISO, DIN, PN, ANSI bolts, screws, nuts, washers, bearings, keys, circlips, pins) directly from Autodesk Inventor's Content Center using a cached local index with batch placement support.
- **Parameters:** `action` (string), `query` (string), `category` (string), `family` (string), `filter` (object/string), `row_index` (integer), `document` (string), `place_in_assembly` (boolean), `as_custom` (boolean), `custom_path` (string), `x_mm` (number), `y_mm` (number), `z_mm` (number), `axis_dir` (array), `face_point_mm` (array), `local_axis` (string), `flip_axis` (boolean), `matrix` (array), `matrix_mm` (array), `copies` (array), `items` (array), `grounded` (boolean), `limit` (integer), `refresh_cache` (boolean), `wait_approval` (boolean)

### `inventor_company_library`
Searches and places company/project library parts (`.ipt`, `.iam`, `.step`) from active `.ipj` `LibraryPaths` and user-configured Company Library folders. Strictly read-only — AI can reference and place library parts, never overwrite them.
- **Parameters:** `action` (string), `query` (string), `ext` (string), `path` (string), `document` (string), `items` (array), `x_mm` (number), `y_mm` (number), `z_mm` (number), `grounded` (boolean), `limit` (integer), `wait_approval` (boolean)

---

## 5. 2D Technical Drawings & Batch Exports

### `zidro_draw_2d`
Deterministic 2D Technical Drawing Engine exposing **51 native drawing commands** (views, sections, detail views, linear/diameter/radius/ordinate dimensions, fits/tolerances, GD&T, surface texture symbols, `simplify_gear`, Parts Lists, balloons, title block fields, and batch command execution) calibrated to your `.zidroprofile` company standards.
- **Parameters:** `command` (string), `params` (object), `commands` (array — batch mode), `document` (string), `include_sheet_state` (boolean), `include_tagged_image` (boolean), `crop_view` (string), `region_sheet_mm` (array), `width` (integer), `save_path` (string)

### `zidro_export_hub`
Batch production release exporter supporting loose PDFs, merged PDF Drawing Book (with Table of Contents and custom watermark), sheet-metal DXF flat patterns, STEP, DWG, STL, Excel/CSV BOMs, `.zip` archive packaging, and pre-flight audits for missing or outdated 2D drawings.
- **Parameters:** `action*` (string), `params` (object)

---

## 6. Zidro Rewind Version History & ZPart Configurators

### `zidro_history`
Lists saved local Zidro Rewind versions (`v1`, `v2`, `v3`...) for the active file or entire project with timestamps, authors, parent lineage, and change summaries.
- **Parameters:** `document` (string), `scope` (string), `limit` (integer)

### `zidro_diff`
Returns a compact semantic CAD Diff (added/removed features, changed parameters & driven features, mass/bounding-box delta, assembly parts/constraints, or drawing views/dimensions) between two Rewind snapshots or between `HEAD` and current state.
- **Parameters:** `document` (string), `from_version` (string), `to_version` (string)

### `zidro_restore`
Atomically restores a saved Zidro Rewind snapshot (with dependencies; respects read-only and Autodesk Vault files) to immediately roll back failed modeling steps or design experiments.
- **Parameters:** `version_id*` (string), `document` (string), `only_file` (boolean)

### `zidro_zpart_inspect`
Inspects ZPart / ZAssembly no-code configurator metadata, tabs, sliders, dropdowns, variant tables, and Part Number formulas on an `.ipt` or `.iam` document.
- **Parameters:** `document` (string)

### `zidro_zpart_edit`
Deterministic ZPart Configurator Engine (`facts`, `batch`, `verify`, `save`) to build and validate mistake-proof visual configurators without writing raw iLogic.
- **Parameters:** `action*` (string), `document` (string), `params` (object)
