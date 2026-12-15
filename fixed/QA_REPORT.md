# Wulensi–Dakpam Road Survey QA Report & Civil 3D Import Guide

**Coordinate System:** Ghana Metre Grid (Leigon / `EPSG:25000`)  
**Import Format:** `PENZD` (Point Number, Easting, Northing, Elevation, Description) — **Metres**  
**Surveyed Main Alignment Length:** 11,805.6 m (~11.81 km, Km `0+000` Wulensi to Dakpam T-junction `11+765` + ~95 m intersecting road)  
**Lot Split:** Lot 1 = `6,017.8 m` (`0+000` to `6+000`), Lot 2 = `5,787.8 m` (`6+000` to Dakpam T-junction)  
**Total Cleaned Unique Points:** 5,542 (EG Surface: 5,350 | Excluded EG Sliver `RR_THICK`: 1 | Pillars: 26 | Culverts: 20 | Utilities: 80 | Encumbrances: 65)

## 1. Summary of Files Created in `fixed/`

| File | Points | PID Range | Purpose in Civil 3D |
|---|---:|---|---|
| `01_ALL_PILLARS_FIXED.csv` | 26 | `50001–50026` | Clean master control pillars (`GHA_WD_22_01`–`26`) |
| `02_LOT1_ALL_FIXED.csv` | 2,826 | `104–11460` | Full cleaned Lot 1 dataset (original PIDs preserved; duplicate Pillar 3 `PID 355` removed) |
| `03_LOT2_ALL_FIXED.csv` | 2,690 | `20104–24372` | Full cleaned Lot 2 dataset (`PID + 20000` offset removes 1,316 collisions with Lot 1) |
| `04_COMBINED_ALL_POINTS_PENZD.csv` | 5,542 | `104–50026` | Single combined master file (all features, zero PID collisions) |
| `c3d_import/EG_SURFACE_COMBINED_PENZD.csv` | 5,350 | `104–24372` | **Import directly into your `EG` TIN Surface** (excludes buildings, poles, hydrants, pillars, culverts, and `RR_THICK` sliver `PID 21348`) |
| `c3d_import/EG_SURFACE_LOT1_PENZD.csv` | 2,677 | `104–11460` | Lot 1 `EG` surface points only |
| `c3d_import/EG_SURFACE_LOT2_PENZD.csv` | 2,673 | `20104–24372` | Lot 2 `EG` surface points only (includes Dakpam T-junction `DRN`; excludes `RR_THICK` `PID 21348`) |
| `c3d_import/CONTROL_PILLARS_PENZD.csv` | 26 | `50001–50026` | Import into Point Group `CONTROL_PILLARS` (exclude from `EG`) |
| `c3d_import/NON_SURFACE_CULVERTS_PENZD.csv` | 20 | `945–23968` | Import into Point Group `CULVERTS` & project onto Profile View |
| `c3d_import/NON_SURFACE_UTILITIES_PENZD.csv` | 80 | `109–21442` | Import into Point Group `UTILITIES` (`HT`, `HT_STAY`, `EP`, `EP_STAY`, `HYDRANT`) |
| `c3d_import/NON_SURFACE_ENCUMBRANCES_PENZD.csv` | 65 | `162–24329` | Import into Point Group `ENCUMBRANCES` (`BD*`, `WALL`, `FOREST`, `CASHEW`) |
| `c3d_import/EXISTING_ROAD_BREAKLINES.dxf` | — | — | R12 3D Polylines (`EX_ROAD_CL`, `EX_ROAD_RL`, `EX_ROAD_RR`, `EX_JUNCTION_*`, **0 crossings**) + labeled markers ready to XREF/Insert into Civil 3D |
| `POINT_CHANGES_LOG.csv` | — | — | Row-by-row audit trail of every code fix, renumbering, and exclusion |
| `WULENSI_DAKPAM_GOOGLE_EARTH.kml` | — | — | Georeferenced Google Earth route, chainages, pillars, culverts, utilities & encumbrances (`EPSG:25000` → WGS84) |
| `WULENSI_DAKPAM_QA_PREVIEW.html` | — | — | Interactive Plan + Longitudinal Profile + Pinch-Point QA Explorer (open in any browser) |

## 2. Critical Fixes Applied

1. **Resolved 1,316 Point ID collisions** between Lot 1 and Lot 2 by adding `+20000` to all Lot 2 Point IDs (`20104–24372`, preserving original 4-digit field numbers in the last 4 digits).

2. **Resolved 2 duplicate Pillar IDs** (`11461`, `11462`) in `ALL PILLARS.csv` by assigning `50001–50026` (`GHA_WD_22_01`–`26`), and removed the redundant Observation 1 duplicate of Pillar 3 (`PID 355`, 18 mm off average) from Lot 1.

3. **Fixed 10 miscoded survey points & resolved 4 breakline crossings:**

   - Lot 1 Line 1758 (`PID 10381`): `GL` → `CL` (closed a 50.9 m artificial centerline gap near Km `1+475`).

   - Lot 2 Lines 663–665 (`PID 775–777` → `20775–20777`): `CL` → `GL` (3 right-side ground shots near Km `9+000` that would have created a centerline spike).

   - Lot 2 Lines 1928–1929 (`PID 3602–3603` → `23602–23603`): swapped `CL` ↔ `RL` near Km `8+533`, and Line 1931 (`PID 3605` → `23605`): `GL` → `RL` (2.57 m left of `CL 23604`), eliminating 2 crossings between `EX_ROAD_CL` and `EX_ROAD_RL`.

   - Lot 2 Lines 2461–2463 (`PID 4143–4145` → `24143–24145`): `RL` → `GL` (3 left-side ground shots stepping 4.3–11.1 m outward from `RL 24142` near Km `10+850` that caused an edge breakline reversal).

   - **Dakpam T-junction breaklines:** Separated main-road terminal shots (`PID 24336 CL 11+765` and `PID 24337 RL`) from the intersecting cross-road polylines (`EX_JUNCTION_CL` and `EX_JUNCTION_EDGES`), eliminating 2 breakline crossings and a 92.4° detour kink.

   - **EG micro-sliver exclusion:** Excluded `PID 21348` (`RR_THICK`, 91 mm drop over 0.13 m from `RR 21347`) from `EG_SURFACE_*` CSVs while preserving it in the master `03_LOT2_ALL_FIXED.csv` / `04_COMBINED_ALL_POINTS_PENZD.csv` archive.

4. **Fixed encoding & field typos:** Replaced Windows-1252 `×` (`0xD7`) in Lot 1 lines 837–839 (`BOX CUL 2/2×2` → `BC_2x2x2` / `BC_2x2x2_INV`), fixed `RR1+)60` → `RR 1+600`, fixed the right-crew 1-km typo (`RR 9+00`/`RR9+700.`/`RR9+800` → `RR 8+000`/`8+700`/`8+800`), fixed `FORES` → `FOREST`, and standardized all box culvert and utility codes for Civil 3D Description Key wildcards (`CL*`, `RL*`, `RR*`, `BC*`, `HT*`, `EP*`, `BD*`, `GHA*`).

## 3. Civil Engineering QA Findings & Design Pinch Points

### 3.1 Existing Terrain & Vertical Profile

- **Elevation range:** `104.85 m` (Culvert 3 valley, Km `10+160`) to `162.12 m` (Wulensi start, Km `0+000`).

- **Steepest existing centerline grades:** Uphill `+11.93%` (Km 10+136.1–Km 10+159.2), Downhill `-10.15%` (Km 10+159.2–Km 10+183.2).

- **Raised / Humpback Culvert Approaches (Key Vertical Design Finding):** All **8 segments ≥ 5.0% existing grade** occur on the approaches to the **3 raised concrete box culverts**—most severely at **Culvert 3 (Km `10+159`)**, where the culvert deck sits at `108.51 m` while approaches drop to `105.76 m` / `106.07 m` (`+11.93%` / `-10.15%`). Expect ~2.5 m approach embankment fill (and guardrails/riprap) in Civil 3D to achieve smooth vertical curves and adequate culvert cover.

- **Skipped left/CL survey station:** One 49.6 m centerline gap in Lot 2 between `PID 24250` and `PID 24256` (~Km `11+375`, where right-side `RR` `PID 21371` *was* surveyed). The TIN interpolates smoothly across it, but check cross-sections at Km `11+375`.

### 3.2 Major Box Culvert Crossings (Fixed Vertical Controls)

| Crossing | Approx. Chainage | Existing CL Z (m) | Culvert Top Z (m) | Invert Z (m) | Top–Inv Height (m) | Engineering Note |
|---|---|---:|---:|---:|---:|---|
| Culvert 1 (Lot 1) | Km 3+650.9 | 112.47 | 112.99–113.11 | 109.63–109.74 | 3.48 | DISCREPANCY: Right crew coded 2/2x2, Left crew coded 3*3 BC / 2/3*3BC. Top-to-invert = 3.30-3.35m -> field-verify cell dimensions. |
| Culvert 2 (Lot 1) | Km 5+452.8 | 115.42 | 115.51–115.66 | 113.02–113.08 | 2.64 | Coded 2/3*3 BC both sides. Top-to-invert = 2.53m (check for silting or 2.0-2.2m clear height). |
| Culvert 3 (Lot 2) | Km 10+157.6 | 108.17 | 108.47–108.49 | 105.18–105.31 | 3.31 | Lowest valley on route (invert 105.18-105.31m, L->R drop 0.13m). Top-to-invert = 3.17-3.31m (2/3*3 BC). |

### 3.3 Utility & Encumbrance Pinch Points

- **Utilities (`NON_SURFACE_UTILITIES_PENZD.csv`):** 80 points total — **24 points lie within 10.0 m of the existing centerline** (mostly Lot 1 `HT` poles, `HT_STAY`s, `EP`/`EP_STAY`, and 4 `HYDRANT` shots at Km `0+000`). Plan pole relocation or slight horizontal alignment shifts.

- **Buildings & Walls (`BD*`, `WALL`):** 57 points in Lot 1 — **21 points lie within 12.0 m of existing CL** (expect kerb/U-drain town cross-section in built-up zones to minimize demolition).

- **Vegetation / Cash Crops (`FOREST`, `CASHEW`):** 8 surveyed boundary markers in Lot 2 between Km `10+850` and Km `11+770` (offsets 7.7–11.6 m from CL — flag for compensation/RoW clearance).

### 3.4 Survey Corridor Swath Width Check (Per 500 m)

*Check bins where Left or Right survey offset < 15 m if you anticipate deep cut/fill daylighting:*

| Chainage Bin | Max Left Offset (m) | Max Right Offset (m) | Total Swath (m) | Median Existing Road Width (m) |
|---|---:|---:|---:|---:|
| Km 0+000.0 – Km 0+500.0 | 22.9 | 24.1 | 47.0 | 4.36 |
| Km 0+500.0 – Km 1+000.0 | 19.4 | 23.4 | 42.7 | 4.18 |
| Km 1+000.0 – Km 1+500.0 | 18.9 | 25.6 | 44.4 | 3.86 |
| Km 1+500.0 – Km 2+000.0 | 19.6 | 23.8 | 43.4 | 4.10 |
| Km 2+000.0 – Km 2+500.0 | 20.7 | 26.3 | 47.1 | 4.01 |
| Km 2+500.0 – Km 3+000.0 | 16.4 | 21.3 | 37.7 | 3.74 |
| Km 3+000.0 – Km 3+500.0 | 21.6 | 25.8 | 47.4 | 4.23 |
| Km 3+500.0 – Km 4+000.0 | 17.7 | 24.9 | 42.6 | 4.26 |
| Km 4+000.0 – Km 4+500.0 | 16.5 | 21.8 | 38.3 | 4.15 |
| Km 4+500.0 – Km 5+000.0 | 17.1 | 23.1 | 40.2 | 3.26 |
| Km 5+000.0 – Km 5+500.0 | 21.5 | 23.2 | 44.7 | 4.17 |
| Km 5+500.0 – Km 6+000.0 | 21.9 | 23.0 | 44.9 | 4.78 |
| Km 6+000.0 – Km 6+500.0 | 24.1 | 25.9 | 50.0 | 4.60 |
| Km 6+500.0 – Km 7+000.0 | 19.6 | 22.0 | 41.6 | 3.38 |
| Km 7+000.0 – Km 7+500.0 | 18.6 | 19.6 | 38.1 | 3.17 |
| Km 7+500.0 – Km 8+000.0 | 16.5 | 19.0 | 35.5 | 2.92 |
| Km 8+000.0 – Km 8+500.0 | 16.6 | 20.1 | 36.7 | 2.61 |
| Km 8+500.0 – Km 9+000.0 | 18.3 | 21.2 | 39.5 | 3.09 |
| Km 9+000.0 – Km 9+500.0 | 17.1 | 19.4 | 36.6 | 3.32 |
| Km 9+500.0 – Km 10+000.0 | 19.7 | 30.8 | 50.6 | 5.39 |
| Km 10+000.0 – Km 10+500.0 | 38.6 | 34.7 | 73.2 | 5.98 |
| Km 10+500.0 – Km 11+000.0 | 16.2 | 26.1 | 42.3 | 3.80 |
| Km 11+000.0 – Km 11+500.0 | 13.3 | 26.3 | 39.6 ⚠️ | 3.40 |
| Km 11+500.0 – Km 12+000.0 | 14.0 | 24.6 | 38.6 | 3.27 |

### 3.5 Control Pillars QA (`WULENSI DAKPAM PILLARS.xlsx`)

- 26 control pillars (`GHA_WD_22_01`–`26`, 13 intervisible pairs roughly every 1 km).

- Max Observation 1 vs. Observation 2 residuals: **ΔE = 39.0 mm**, **ΔN = 49.0 mm**, **ΔZ = 46.0 mm** (worst vertical spread on `GHA WD 22 23`). Note: `GHA_WD_22_08` (Pillar 8, Row 9 in `WULENSI DAKPAM PILLARS.xlsx`) has identical Obs 1 and Obs 2 values (`PID 8`, Δ = 0) — i.e., no independent check observation.

- **Recommendation:** Acceptable for preliminary & detailed geometric design, but require spirit-leveling / differential leveling traverse across all 26 pillars prior to construction setting-out.

## 4. Quick Civil 3D Import Sequence

1. New Metric drawing → `Edit Drawing Settings` → Units = **Metres**, Coordinate System = **Ghana Metre Grid (`EPSG:25000`)**.

2. `Insert → Points from File` → choose format **`PENZD (comma delimited)`** and import:

   - `c3d_import/EG_SURFACE_COMBINED_PENZD.csv` → check *Add Points to Point Group* → name `EG_SURFACE`.

   - `c3d_import/CONTROL_PILLARS_PENZD.csv` → Point Group `CONTROL_PILLARS`.

   - `c3d_import/NON_SURFACE_CULVERTS_PENZD.csv` → Point Group `CULVERTS`.

   - `c3d_import/NON_SURFACE_UTILITIES_PENZD.csv` → Point Group `UTILITIES`.

   - `c3d_import/NON_SURFACE_ENCUMBRANCES_PENZD.csv` → Point Group `ENCUMBRANCES`.

3. `INSERT` (at `0,0,0`, scale `1`, Explode) or `XREF` `c3d_import/EXISTING_ROAD_BREAKLINES.dxf`. If you explode it alongside the COGO point groups above, freeze or delete the 4 DXF marker layers (`EX_PILLARS`, `EX_CULVERTS`, `EX_UTILITIES`, `EX_ENCUMBRANCES`) to avoid duplicate labels.

4. Create TIN Surface `EG`: add Point Group `EG_SURFACE`, add the 3D Polylines on layers `EX_ROAD_CL`, `EX_ROAD_RL`, `EX_ROAD_RR`, `EX_JUNCTION_CL`, `EX_JUNCTION_EDGES` as **Standard Breaklines**, and set `Surface Properties → Definition → Build → Use maximum triangle length = Yes (45 m)`. Inspect triangulation at the Dakpam T-junction (`DRN` roadside drain shots) and the 3 raised box culverts.
