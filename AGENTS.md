# Repository Guidelines

## Project Structure

- The root contains the source survey CSVs for Lots 1 and 2, `ALL PILLARS.csv`, and the control-pillar workbook. Preserve these inputs and record survey corrections under `fixed/`.
- `drawings/` contains the Civil 3D drawing and AutoCAD `.scr` scripts. Keep drawing locks (`.dwl`, `.dwl2`), backups (`.bak`), and diagnostic logs out of commits.
- `fixed/` contains cleaned survey data, the QA report, the point change log, and browser and Google Earth previews. Use `fixed/c3d_import/` for point files and road breaklines and `fixed/schedules/` for the pillar and pinch-point schedules.

## Local Workflow

There is no automated build or test suite. Open `drawings/WULENSI-DAKPAM.dwg` in Civil 3D. To check a fresh import, follow `fixed/QA_REPORT.md` in a metric drawing set to Ghana Metre Grid (EPSG:25000). Use **Insert → Points from File** with **PENZD (comma delimited)**. Build the existing-ground (`EG`) TIN from the surface point group and the DXF breaklines. Run `SCRIPT` with `drawings/load_gha_layers.scr` to add the project's layer definitions. Open `fixed/WULENSI_DAKPAM_QA_PREVIEW.html` in a browser to review the plan and profile.

## Style and Naming

Keep Civil 3D point files headerless, in metres, and in PENZD order (point number, easting, northing, elevation, description). Follow names such as `EG_SURFACE_LOT1_PENZD.csv`, `GHA_WD_22_01`, and `GHA-EX-ROAD-CL`. Match the two-space AutoLISP indentation in `drawings/`. Record point renumbering, code corrections, and exclusions in `fixed/POINT_CHANGES_LOG.csv`.

## Manual Verification

Check point counts and unique IDs against the QA report and confirm control pillars, utilities, culverts, and encumbrances stay out of the EG surface. Check the DXF at 1:1 scale for breakline crossings and inspect TIN triangles at the Dakpam junction and raised culverts. Reconcile affected schedules and previews with the cleaned data.

## Commits and Pull Requests

This project folder has no commit history of its own. Use a short, descriptive subject such as `Correct Lot 2 survey point codes`. In the pull request, list affected lots, files, and chainages, summarize verification, and link any related issue. Include a screenshot for visible drawing, surface, or profile changes.
