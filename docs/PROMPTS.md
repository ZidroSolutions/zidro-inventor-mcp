# Zidro Inventor MCP — Engineering Prompt Recipes

Copy-paste these prompts into **Claude, Cursor, Antigravity, Codex, Windsurf, Kiro, or VS Code** once connected to **Zidro Solutions PRO**.

---

## 1. Full Assembly Health & Collision Audit
> Inspect the active Inventor assembly (`assembly_tree`, `constraints`, `occurrences_detailed`), run a 3D interference check with `ignore_threaded=true`, list any colliding pairs with overlap volumes in mm³, flag any unconstrained components, and capture an isometric screenshot highlighting the issues.

## 2. Parametric Part Design from Scratch (Zero-DOF Sketches)
> Create a new metric part `Mounting_Flange.ipt` in Background Mode: 120 mm OD, 48 mm H7 central bore, 14 mm flange thickness, 28 mm raised hub (72 mm OD), 6× Ø9 mm through-holes on PCD 96 mm with Ø15 × 9 mm counterbores, 1.5×45° chamfers on outer edges, and R3 fillet at the hub transition. Assign Stainless Steel 304, verify all sketches are fully constrained (0 DOF), and show me an isometric screenshot.

## 3. Insert Real ISO Content Center Fasteners
> Inspect the bolt pattern on the active flange assembly, search Inventor's Content Center for ISO 4762 M8×25 socket head cap screws and ISO 7089 M8 plain washers, place them on all 6 holes seated flush against the counterbore faces, constrain them cleanly, and verify zero interference.

## 4. Calibrated 2D Manufacturing Drawing (`.zidroprofile`)
> Using `zidro_draw_2d` in Background Mode, create a production 2D drawing for the active part using our calibrated company profile: main front view, full section A-A, shaded isometric view, critical functional dimensions with ISO fits (H7/g6), Ra 1.6 surface finish on bearing seats, and general tolerance note ISO 2768-mK. Capture a screenshot of the finished sheet and fix any overlapping text or leader lines.

## 5. Assembly Drawing with Parts List & Balloons
> Generate an A2 assembly drawing for the active `.iam` using `zidro_draw_2d`: exploded or section front view, side view, shaded isometric view, automatic Parts List in the bottom-right corner above the title block, and neatly aligned balloons pointing to every major component.

## 6. Rapid Design Variant + Semantic CAD Diff
> Update user parameter `WallThickness` from `8 mm` to `10 mm` using `inventor_set_parameter`, rebuild the assembly, run `zidro_diff` to show the exact mass and bounding-box change, and check for new collisions. If any collision appears, roll back immediately with `zidro_restore`.

## 7. Safe Rollback with Zidro Rewind
> Show me the last 5 Zidro Rewind snapshots for the active assembly using `zidro_history`, summarize what changed between `v2` and current state with `zidro_diff`, and restore `v2` atomically.

## 8. One-Click Production Release Package (Export Hub)
> Run a pre-flight audit on the active assembly with `zidro_export_hub` and tell me which parts are missing or have outdated 2D drawings. Then export a merged PDF Drawing Book (with Table of Contents), sheet-metal flat-pattern DXFs grouped by material and thickness, STEP files, an Excel BOM, and package everything into a `.zip` in `C:\CAD_Exports\Release_RevA`.

## 9. No-Code ZPart Configurator from a Standard Part
> Inspect the active parametric bracket with `zidro_zpart_inspect` and `inventor_inspect_model(mode="parameters")`. Build a clean ZPart configurator with `zidro_zpart_edit`: sliders for Length (100–400 mm) and Thickness (4–12 mm), dropdown for Material (S235JR, 304L, Al 6061), an automatic Part Number formula `BRK-{Length}-{Thickness}`, and verify all bounds.

## 10. Place Read-Only Company Library Components
> Search our mounted Company Library for NEMA 23 stepper motors using `inventor_company_library`, insert the matching `.ipt`/`.iam` as a read-only reference into the active assembly, and mate its mounting face flush to the motor plate with coaxial shaft alignment.

## 11. Motion Study & MP4 Animation Recording
> Record a smooth 5-second H.264 `.mp4` animation of the crankshaft rotating 0°–720° in the active engine assembly (hiding the HUD, 30 FPS) and save it to `C:\CAD_Exports\OHV141_Cycle.mp4`.

## 12. Batch Sketch Health & Feature Cleanup Check
> Audit every part in the active assembly for sick features, suppressed errors, missing Part Numbers, or unassigned materials, and present a prioritized engineering punch list before production release.
