# EGM2008 Converter - Download

Windows desktop program that converts survey elevations from **MSL to EGM2008** using IDW interpolation
on the 21 Riyadh Municipality control points (Table 4.2, WGS 84 / UTM zone 38N), imports many CSV files at once
and exports Civil 3D point files.

## Download
**[Download EGM2008Converter_Setup_1.4.0.exe](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/EGM2008Converter_Setup_1.4.0.exe)**
(see *Assets* on the release page)

## NEW: LOCAL to EGM2008 Converter 3.6.0 - multi-file DXF / XML / CSV point files (E, N, Z)
**New in 3.6.0: multi CSV / TXT point files** - add many ENZ / NEZ / PENZ / PNEZ / PENZD / PNEZD files at once (AUTO detects the
point-ID column, E/N order and comma / semicolon / tab / space delimiter); output keeps the same header, point IDs, descriptions,
delimiter and decimals - only E, N, Z change. Tested with 500,000 points per file (about 20 s).

Converts **DXF, XML / LandXML and CSV point files** (many at once, all formats in one run) from **LOCAL** coordinates
(WGS84 / UTM 38N, Jeddah MSL 1969) to the **EGM2008 control coordinates**: Easting, Northing and Elevation corrected
together - 2D Helmert (E,N) + vertical plane (Z) + fit to control, calibrated on 11 paired benchmarks (BM03, BM04,
BM 001-009 NMDC). Inside the network the 11 benchmarks reproduce the EGM2008 table exactly; areas outside the
control points get the average dE / dN / dZ of the benchmarks (smooth 250 m transition); leave-one-out accuracy 0.012 m H / 0.019 m Z.
DXF: points, lines, arcs, polylines, 3D polylines, blocks + attributes, text / mtext, hatches, dimensions, wipeouts...
layers and structure kept; elevation labels updated. Permanent control-point database with lock, profiles and backups.
**RIGID SHIFT (default)**: one exact dE / dN / dZ from the control points for every point, so the shape, the triangle
network and the boundaries stay exactly as in the input (surface elevMin / elevMax updated). Hidden triangles
(i="1") that Civil 3D writes outside the real outline are removed, so the surface keeps its true outline after import.
**AREA CHECK**: area before = area after for every surface (2D and 3D) and every closed DXF shape, reported per file.
**Output format = input format**: DXF and XML are edited in place, only the coordinate values change (same lines,
line endings, layers, blocks; LandXML surfaces keep the same points, Faces and triangle network). Outputs keep their names with `_EGM2008`; Excel / CSV conversion report + processing report.

**[Download LocalToEGM2008_Setup_3.6.0.exe](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/LocalToEGM2008_Setup_3.6.0.exe)** -
**[User manual (PDF)](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/User_Manual_LOCAL_to_EGM2008.pdf)** -
**[Sample input + output](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/Sample_Input_and_Output.zip)**

One step: double-click the Setup and press Install - any Windows 10 / 11 64-bit PC, no administrator rights, no Python,
no AutoCAD / Civil 3D, no internet. If SmartScreen appears: **More info -> Run anyway**. Installs alongside the other tools.

## EGM2008 Converter Pro 2.1.0 - Jeddah MSL 1969 to EGM2008 (E, N, Z)
Converts survey elevations from the local **Jeddah MSL 1969** datum to **EGM2008** orthometric heights, calibrated on paired
benchmarks (IDW with configurable power / neighbours / radius, or nearest benchmark).
**New in 2.1.0: E, N and Z corrected together in one run** - Easting/Northing are corrected to the EGM2008 benchmark
coordinates with a 2D Helmert fitted on the same benchmarks (also: constant shift, IDW, or OFF for Z only). 9-page app: Dashboard, Import Files
(multi CSV / XML / LandXML, folders, drag & drop), Control Points Manager (auto-match BM 001 = BM 1, manual match, target
EGM2008 column selection - never assumed), Coordinate System Settings (PROJ, offline), Transformation Settings, Process Files,
Validation & Accuracy Report (leave-one-out, RMSE, residual chart), Export Results (PENZD / PNEZD / Extended CSV / XML / XLSX /
PDF), Project History (audit trail).

**[Download EGM2008ConverterPro_Setup_2.1.0.exe](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/EGM2008ConverterPro_Setup_2.1.0.exe)** -
**[User manual (PDF)](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/User_Manual_EGM2008_Converter_Pro.pdf)**

One step: double-click the Setup and press Install - any Windows 10 / 11 64-bit PC, no administrator rights, no Python, no
internet, no activation. If SmartScreen appears: **More info -> Run anyway**. Installs alongside EGM2008 Converter 1.x.

## Surf2XML for Civil 3D (2018 - 2027)
Civil 3D plugin: exports **every TIN surface in a DWG (or all open DWGs) to its own LandXML file**, with renaming
(edit each name, or a template such as `{DWG}_{SURFACE}`). Optionally opens the exported files in EGM2008 Converter.
**New in 1.2.0: Convert Surfaces to EGM2008** - converts many surfaces at once inside Civil 3D into new surfaces named `<name>_EGM2008` (same triangulation, every vertex corrected by IDW, originals unchanged).

**[Download Surf2XML_Civil3D_Setup_1.2.0.exe](https://github.com/hassansabery18-commits/EGM2008Converter-Download/releases/latest/download/Surf2XML_Civil3D_Setup_1.2.0.exe)**

1. Close Civil 3D, run the installer (one click, no administrator rights).
2. Start Civil 3D: use the **Surf2XML** ribbon tab (Export Surfaces to LandXML, EGM2008 Converter, Help), or type **SURF2XML** / **S2X**. If asked, choose *Always Load*.

## Install EGM2008 Converter (any Windows 10 / 11, 64-bit)
1. Run `EGM2008Converter_Setup_1.4.0.exe` - no administrator rights needed.
2. If Windows SmartScreen appears: **More info -> Run anyway** (the installer is not code-signed).
3. Start **EGM2008 Converter** from the desktop shortcut.

## Features
- Import formats: PENZD, PNEZD, PENZ, PNEZ, ENZD, NEZD, ENZ, NEZ, custom columns (comma, semicolon, tab, space)
- Export formats: PENZD, PNEZD, PENZ, PNEZ, ENZ, NEZ - comma / space / tab delimited
- IDW (P = 2, K = 4 by default), exact match to control points, OK / WARNING / ERROR status per point
- Full IDW audit per point, quality control (control data verification, cross-validation, independent check points)
- **LandXML conversion (multiple files at once: add files, add folder, drag & drop)**: Civil 3D surfaces (TIN points), breaklines, COGO points and 3D feature lines, each vertex corrected by IDW
- Excel report export

Every installer is tested automatically on Windows before release (self-test of 153 points with byte-identical
expected output files, normal open/close test, silent install, installed self-test, uninstall).

Prepared by Hassan Sabery.
