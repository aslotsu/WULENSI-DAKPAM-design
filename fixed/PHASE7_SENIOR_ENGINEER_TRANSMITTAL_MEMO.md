# MEMORANDUM — PRELIMINARY GEOMETRIC DESIGN REVIEW TRANSMITTAL

**TO:** Senior Engineer, Survey & Design (S&D) Division, Ghana Highway Authority (GHA)  
**FROM:** Alfred Lotsu, Engineer-in-Training (EIT), Survey & Design Division  
**DATE:** December 2026  
**PROJECT:** Upgrading of Wulensi–Dakpam Road (11.78 km — Lot 1: Km `0+000`–`6+000`; Lot 2: Km `6+000`–`11+781` + Dakpam `R29` T-Junction)  
**STATUS:** `PRELIMINARY DESIGN — FOR REVIEW (REV P01)`  
**DESIGN STANDARD:** *Ghana Road Design Guide (GRDG, 2023)* — Design Class `C1` (Rural Trunk, `80 km/h`) / `C2` (Built-Up Villages, `50 km/h`)  
**COORDINATE SYSTEM:** Leigon / Ghana Metre Grid (`EPSG:25000`, Metres)

---

## 1. Executive Summary & Design Basis

The preliminary geometric design and 3D corridor model for the **11.78 km Wulensi–Dakpam Road** (`WD-MAIN-CL`: `0+000.00` to `11+780.64`) and the **Dakpam `R29` T-Junction** (`DAKPAM_CROSS_CL`: `0+000.00` to `0+107.93`, tied flush at `11+780.64` / `0+053.68`, `Elev. 143.724 m`) have been completed in Autodesk Civil 3D 2027 and are submitted herewith for Senior Engineer review.

| Design Parameter | Adopted Basis (GRDG 2023) | Compliance Summary |
|---|---|---|
| **Design Speeds & Zoning** | `80 km/h` Rural (`C1`); `50 km/h` Built-Up (`C2`) w/ `200–300 m` gateways | Wulensi (`0+000–0+300`), Mid-Village (`3+900–4+750`), Dakpam approach (`11+550–11+781`) |
| **Carriageway & Shoulders** | `7.30 m` (`2 × 3.65 m`, `-2.5%` AC) + **`1.50 m` shoulders** (`-4.0%`, Class C abs min) | `10.30 m` rural formation; town kerb + `0.60 × 0.60 m` vertical RC U-drain + `1.50 m` walkways |
| **Horizontal Alignment** | `R_min = 230 m` abs / `420 m` des; no spiral for `R ≥ 580 m`; `e_max = 6%` rural / `5%` urban | `24` curves (`20/24` desirable `R ≥ 580 m`), `100%` of CL inside surveyed `EG`, `0` superelevation overlaps |
| **Vertical Alignment** | `|g| ≤ 4%` des (`≥ 0.4%` min); `K_crest ≥ 30`, `K_sag ≥ 24`, `L_vc ≥ 70 m` | `12` grades (`0.41%–2.36%`), `11` parabolic curves (`L = 120 m`), `+1.68 m` to `+2.26 m` culvert cover |
| **Assemblies & Corridor** | 4 verified assemblies (`WD_RURAL_80`, `WD_TOWN_50_UDRAIN`, `WD_CULV3_HIGHFILL`, `WD_DAKPAM_R29`) | `0` overlaps, `0` unattached parts; `5` baselines / `12` regions incl. `12.0 m` SE & SW `R29` curb returns |
| **Preliminary Pavement** | `50 mm` AC + `150 mm` Crushed Rock Base + `250 mm` Gravel Subbase (`0.45 m` total) | Subject to final Geotech/Materials CBR & ESAL confirmation |

---

## 2. Verified 3D Earthworks & Preliminary BOQ (`475` Sections @ `25 m`)

Computed from bounded Civil 3D corridor surfaces (`EG` vs. `WD-CORR-DATUM`, Average End Area) and closed corridor shapes (`fixed/schedules/WD_EARTHWORKS_REPORT.html` & `WD_STRUCTURES_BOQ_REPORT.html`):

| Pay Item | Lot 1 (`0+000–6+000`) | Lot 2 (`6+000–11+762`) | Total Corridor | Engineering Note |
|---|---:|---:|---:|---|
| **Cut to Subgrade** | `84,176.0 m³` | `87,896.4 m³` | **`172,072.4 m³`** | Peak cut `103.3 m²` @ `9+525` |
| **Compacted Fill** | `82,509.6 m³` | `58,102.5 m³` | **`140,612.1 m³`** | Peak fill `101.5 m²` @ `5+375` |
| **Net Earthworks (`C − F`)** | `+1,666.3 m³` (`1.02`) | `+29,793.9 m³` (`1.51`) | **`+31,460.3 m³` (`1.22`)** | At `0.85×` usable/compaction factor: `146,262 m³` vs `140,612 m³` (**~4% net balance — minimal borrow**) |
| **Asphalt Concrete (`50 mm`)** | `3,014.1 m³` | `3,027.0 m³` | **`6,041.1 m³`** | Verified within `0.2%` of independent hand calc |
| **Crushed Rock Base (`150 mm`)** | `9,733.5 m³` | `9,868.0 m³` | **`19,601.5 m³`** | Includes `4:1` shoulder base extension |
| **Gravel Subbase (`250 mm`)** | `18,862.1 m³` | `18,813.2 m³` | **`37,675.3 m³`** | Includes town kerb subbase & shoulder taper |
| **Town RC U-Drain (`0.6×0.6 m`)** | `567.0 m³` | — | **`567.0 m³`** | `1,800 lin.m` (`900 m × 2` sides) × `0.315 m²/m` (`0.15 m` vertical walls/base) |
| **Town Sidewalks (`1.5×0.10 m`)** | `270.0 m³` | — | **`270.0 m³`** | `1,800 lin.m` × `0.150 m²/m` |
| **Town Kerb & Gutter** | `~198.0 m³` | — | **`~198.0 m³`** | `1,800 lin.m` precast/cast-in-situ kerb & gutter |

---

## 3. Items Requiring Senior Engineer Decision / Field Action Prior to Final Design

1. **Critical Village Building Encroachments (`Km 4+080 – 4+618`, 38 structures):** Compact vertical-wall U-drain (`0.90 m` total width) was adopted to minimize RoW take, **but** structures at **`Km 4+324.4` (`PID 11063`, `3.72 m L`)** and **`Km 4+275.1` (`PID 11053`, `4.98 m L`)** remain inside the formation footprint (plus `Km 4+435.9`, `5.30 m R`). *Decision requested:* Confirm RAP compensation/demolition vs. localized CL micro-shift / covered U-drain walkway. (Full 58-item register in `fixed/schedules/PINCH_POINT_SCHEDULE.csv`.)
2. **Box Culvert 1 Field Dimension Discrepancy (`Km 3+651`):** Survey codes conflict between `BC_2x2x2` and `BC_2x3x3` (top–invert span `3.35 m`). *Action:* Field-verify actual cell dimensions and structural soundness of all 3 existing box culverts alongside hydrological verification (Phase 3B, Bimbila IDF / HY-8).
3. **Topographic Survey Edge Infill (`7.4%` Outer Batter Clips):** Corridor daylighting achieved **`92.6%`** (`1,971 / 2,128` half-stations) on surveyed `EG`. The remaining `157` Event Viewer daylight misses occur strictly where the field survey strip ended `7–10 m` from centerline — notably **Km `0+100–0+900` Left (`30`)**, **Km `9+000–10+000` Left (`18`)**, and the narrow `13.3 m` Left swath at **Km `10+500–11+500` (`27`)**, plus the `49.6 m` longitudinal survey gap at **Km `11+375`** (bridged with `55 m` `EG` max triangle length). *Action:* Request `10 m` left infill topographic survey in these zones prior to Final Design / Construction Issue.
4. **Survey Control Verification (`26` Pillars, `13` Intervisible Pairs):** **`GHA_WD_22_08`** (`Km ~2+987`) has no independent second observation in the raw control workbook (Obs 1 duplicated), and **`GHA_WD_22_23`** (`Km 10+884`) exhibits a `46 mm` vertical spread (`dZ`). *Action:* Confirm check traverse & closed spirit-level run across all 26 beacons prior to construction setting-out.
5. **Utility Relocations (NEDCo / GWCL):** Multiple `HT`/`EP` poles, stays (`PID 114`, `10025`, `11033`, `1455` @ `5.77 m R`), and hydrants in Wulensi (`0+000–0+250`), Mid-Village (`4+150–4+450`), and Lot 1/2 seam (`5+880–5+980`) require relocation quotes.
6. **Pavement & Hydrology Confirmation:** Confirm final pavement layer depths from Geotech/Materials report and complete Phase 3B QGIS catchment delineation + HY-8 hydraulic check (`25-yr`/`50-yr` for Culverts 1–3; `10-yr`/`25-yr` for ditches & U-drains using Bimbila IDF, GRDG App. C p. C-24).

---

## 4. Transmitted Project Package Inventory

- **Master Design Model:** `drawings/WULENSI-DAKPAM.dwg` (`EPSG:25000`, `EG`, Alignments, Profiles, 4 Assemblies, `WD-CORRIDOR`, `WD-CORR-TOP`, `WD-CORR-DATUM`, `475` Sample Lines)
- **Plan & Profile Sheets (`HOR 1:1000; VER 1:200`, A3 monochrome, GHA S&D Template):** `drawings/VFG_WD_MAIN (1) - (2).dwg` (`37` mainline sheets) + `drawings/VFG_WD_MAIN - (1).dwg` (`1` Dakpam `R29` sheet) + Sheet Set `drawings/VFG_WD_MAIN.dst`
- **Cross-Section Production DWG:** `drawings/WD_XS_PRODUCTION.dwg` (`475` full `25 m` Civil 3D cross-sections for earthworks verification)
- **Published Final PDF Binders (`fixed/final_pdfs/` — `69 / 69` Uniform A3 Sheets Verified):**
  - `WD_00_COVER_AND_TCS_SHEETS.pdf` (`4` A3 sheets: Official GHA Cover Sheet + 3 Typical Cross Sections `GHA/WD/TCS/1..3` incl. 1:20 Vertical RC U-Drain Detail A; editable CAD source in `drawings/WD_TYPICAL_CROSS_SECTIONS.dxf`)
  - `WD_01_MAINLINE_PP_37_SHEETS.pdf` (`37` A3 sheets, bookmarked `0+000`–`11+782`, `37/37` verified `FG`/`EG` curves, all 6 GHA bands)
  - `WD_02_DAKPAM_R29_PP_1_SHEET.pdf` (`1` A3 sheet, Dakpam `R29` T-Junction `0+000`–`0+108`)
  - `WD_03_CROSS_SECTIONS_27_A3_SHEETS.pdf` (`27` A3 sheets, `3 × 3 = 9` sections/sheet, `HOR 1:300; VER 1:150`, `241` plotted stations @ `50 m` + Culverts 1–3, extracted directly from Civil 3D `EG` / `WD-CORR-TOP` / `WD-CORR-DATUM`; `25 m` sampling retained in Civil 3D for earthworks)
- **Schedules & Reports (`fixed/schedules/`):**
  - `WULENSI_DAKPAM_SCHEDULES.xlsx` (`Control_Pillar_Schedule`, `Pinch_Point_Schedule`, `Summary_Dashboard`)
  - `WD_EARTHWORKS_REPORT.html` & `WD_STRUCTURES_BOQ_REPORT.html`
  - `WD_SETTING_OUT_ALIGNMENT.html` (`WD-MAIN-CL` `0+000.00`–`11+781.95` @ `25.00 m`, `473` station rows in `EPSG:25000`)
- **Survey QA & Audit Trail:** `fixed/QA_REPORT.md`, `fixed/POINT_CHANGES_LOG.csv` (`216` logged fixes), `fixed/WULENSI_DAKPAM_QA_PREVIEW.html`, `fixed/WULENSI_DAKPAM_GOOGLE_EARTH.kml`

---

## 5. GRDG (2023) Appendix G — Preliminary Geometric Design Check Sheet

| Check Area (GRDG App. G) | Requirement / Criterion | Status | Verification Evidence / Remarks |
|---|---|:-:|---|
| **G.1 Basic Conditions & Survey** | Datum `EPSG:25000`, verified control pillars, crossing-free breaklines, clean `EG` TIN | **PASS** | `5,350` EG pts, `6/6` breaklines (`0` crossings), verified on live `GEOMAP`; Pillar 8 & 23 flagged for field check |
| **G.2 Design Speed & Zoning** | Consistent `80 km/h` (`C1`) / `50 km/h` (`C2`) with `200–300 m` gateways | **PASS** | Speed zones applied on `WD-MAIN-CL`; village gateways at Wulensi, Mid-Village & Dakpam |
| **G.3 Horizontal Alignment** | `R ≥ 230 m` (`420 m` des), spirals if `R < 580 m`, `L_min ≥ 140 m` (`Δ>7°`), `0` broken-back bends | **PASS** | `20/24` curves `R ≥ 580 m`; `100%` of CL inside `EG`; `0` Civil 3D criteria errors |
| **G.4 Superelevation** | `e_max ≤ 9%` rural (`6%` used) / `≤ 5%` urban, runoff `1/200` (`80`) & `1/150` (`50`), `0` overlaps | **PASS** | `24` regions audited (`WULENSI-DAKPAM.csv`), `0` overlaps, `0` urban `>5%` violations; wired to all rural/town lanes & shoulders |
| **G.5 Vertical Alignment** | `0.4% ≤ |g| ≤ 4%` des (`7%` abs), `K_crest ≥ 30`, `K_sag ≥ 24`, `L_vc ≥ 70 m`, positive culvert cover | **PASS** | Grades `0.41%–2.36%`, `L = 120 m` curves, all `K` pass; Culverts 1–3 have `+1.68 m` to `+2.26 m` cover |
| **G.6 Cross-Section & Assemblies** | `7.30 m` carriageway + `1.50 m` shoulders, `Table 6.9` batters, `Table 7.9` high-fill guardrail widening | **PASS** | All 4 assemblies audited `100/100`, `0` overlaps, embedded vertical RC U-drain (`0.6×0.6 m`), W-beam guardrails @ Culvert 3 |
| **G.7 Intersections** | Clean T-junction tie-in to `R29`, primary crown maintained, truck-capable curb returns | **PASS** | `0.0000 m` H / `0.000 m` V tie-in (`143.724 m`), `12.0 m` SE & SW circular fillets built inside `WD-CORRIDOR` |
| **G.8 Earthworks & Volumes** | Balanced Cut/Fill, bounded `DATUM` surface, `25 m` Average End Area volumes & BOQ | **PASS** | `172,072 m³` Cut / `140,612 m³` Fill (`C/F = 1.22`); BOQ verified within `0.2%` of hand calc |
| **G.9 Drainage & Culvert Hydraulics** | Bimbila IDF (`10/25-yr` ditches & U-drains; `25/50-yr` culverts), HY-8 headwater & riprap | **PENDING (Phase 3B)** | QGIS pour points & Bimbila IDF calculator ready (`fixed/gis/`); run HY-8 check prior to Final Design |
| **G.10 Drawing Production & A3 QA** | `1:1000` P&P (`1:200 V`), A3 `3×3` XS, GHA title block, `monochrome.ctb`, `0` overlapping labels | **PASS** | `69/69` uniform A3 PDFs verified (`fixed/final_pdfs/`): `4` Cover/TCS + `37` Mainline P&P + `1` Dakpam `R29` P&P + `27` A3 XS (`241` stations @ `50 m` + culverts; `25 m` kept in C3D) + `25 m` Setting-Out table |

---

**Prepared by:** Alfred Lotsu (EIT) &nbsp;&nbsp;|&nbsp;&nbsp; **Reviewed by:** ______________________ (Senior Engineer, S&D) &nbsp;&nbsp;|&nbsp;&nbsp; **Date:** ____________
