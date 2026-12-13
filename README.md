# Awesome 3D Printing Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated directory of practical open-source software, browser-based pre-slicer utilities, CAD modelers, mesh repair tools, printer firmware, and model libraries for 3D printing makers (FDM & Resin).

> Looking for zero-install browser tools to inspect 3MF build plates, convert 3MF/STL, split oversized STLs, or repair non-manifold meshes locally? Check out **[MeshTooly](https://meshtooly.com/)** (100% client-side, no uploads).

## Contents

- [Slicers (FDM & Resin)](#slicers-fdm--resin)
- [Browser-Based Mesh & Pre-Slicer Utilities](#browser-based-mesh--pre-slicer-utilities)
- [Mesh Inspection, Repair & Sculpting](#mesh-inspection-repair--sculpting)
- [CAD & Parametric 3D Modeling](#cad--parametric-3d-modeling)
- [Printer Firmware & Web Control](#printer-firmware--web-control)
- [Calibration, Filament & Workflow Helpers](#calibration-filament--workflow-helpers)
- [3D Model Repositories](#3d-model-repositories)
- [Quick Tool Comparison](#quick-tool-comparison)
- [STL vs 3MF Quick Reference](#stl-vs-3mf-quick-reference)
- [Contributing](#contributing)

---

## Slicers (FDM & Resin)

- [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) - Feature-rich open-source G-code generator forked from Bambu Studio / PrusaSlicer with built-in calibration tests.
- [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) - Mature open-source FDM/SLA slicer supporting organic supports, multi-material painting, and custom printer profiles.
- [Bambu Studio](https://github.com/bambulab/BambuStudio) - Open-source slicer designed for multi-plate and multi-color 3MF workflows.
- [UltiMaker Cura](https://github.com/Ultimaker/Cura) - Widely used open-source slicer with an extensive community plugin marketplace.
- [SuperSlicer](https://github.com/supermerill/SuperSlicer) - Power-user fork of PrusaSlicer offering fine-grained extrusion and perimeter controls.
- [Kiri:Moto](https://github.com/GridSpace/grid-apps) - Browser-based multi-mode slicer supporting FDM 3D printing, CNC milling, and laser cutting.
- [UVtools](https://github.com/sn4k3/UVtools) - Open-source inspection, island detection, and repair utility for MSLA/DLP resin sliced files.

---

## Browser-Based Mesh & Pre-Slicer Utilities

- [MeshTooly](https://meshtooly.com/) - Free 100% client-side browser toolkit for 3D printing files with zero server uploads:
  - [3MF to STL Converter](https://meshtooly.com/3mf-to-stl) - Extract STL parts locally from multi-object 3MF archives.
  - [STL to 3MF Converter](https://meshtooly.com/stl-to-3mf) - Pack bulky STL meshes into clean, compact 3MF project files.
  - [Online 3MF Viewer](https://meshtooly.com/3mf-viewer) - Inspect 3MF plates, dimensions, and part lists in the browser.
  - [Online STL Splitter](https://meshtooly.com/stl-splitter) - Cut oversized models into printable sections for smaller build plates.
  - [Online STL Repair](https://meshtooly.com/stl-repair) - Detect and fix non-manifold edges, holes, and inverted normals locally.
- [Online 3D Viewer (3dviewer.net)](https://github.com/kovacsv/Online3DViewer) - Open-source web viewer supporting STL, 3MF, OBJ, STEP, and glTF files.
- [Tinkercad](https://www.tinkercad.com/) - Beginner-friendly browser-based CSG solid modeler ideal for quick functional remixing.
- [MakerWorld Parametric Model Maker](https://makerworld.com/) - Web runner for customizable OpenSCAD parametric models.

---

## Mesh Inspection, Repair & Sculpting

- [MeshLab](https://github.com/cnr-isti-vclab/meshlab) - Open-source desktop system for processing, cleaning, remeshing, and inspecting large 3D triangular meshes.
- [Blender](https://github.com/blender/blender) - Full-featured open-source 3D suite with the 3D-Print Toolbox add-on for manifold checks and thickness analysis.
- [Open3D](https://github.com/isl-org/Open3D) - Modern C++ and Python library for 3D data processing, point clouds, and triangle mesh repair.
- [trimesh](https://github.com/mikedh/trimesh) - Pure Python library for loading, analyzing, slicing, and repairing triangular meshes programmatically.
- [Manifold](https://github.com/elalish/manifold) - Fast, guaranteed-manifold geometry library for robust Boolean mesh operations.
- [Admesh](https://github.com/admesh/admesh) - Lightweight open-source CLI tool for checking and repairing binary/ASCII STL files.

---

## CAD & Parametric 3D Modeling

- [FreeCAD](https://github.com/FreeCAD/FreeCAD) - Open-source parametric 3D modeler suited for mechanical parts, enclosures, and STEP exports.
- [OpenSCAD](https://github.com/openscad/openscad) - Script-based programmatic solid CAD modeler widely used for customizable 3D-printable designs.
- [CadQuery](https://github.com/CadQuery/cadquery) - Python parametric CAD scripting framework built on OpenCASCADE.
- [build123d](https://github.com/gumyr/build123d) - Modern Python B-rep CAD library for clean, composable mechanical modeling.
- [SolveSpace](https://github.com/solvespace/solvespace) - Lightweight parametric 2D/3D constraint-based CAD tool.
- [Dune 3D](https://github.com/dune3d/dune3d) - Open-source parametric 3D CAD application with sketch constraints and STEP/STL export.

---

## Printer Firmware & Web Control

- [Klipper](https://github.com/Klipper3d/klipper) - High-speed 3D printer firmware with input shaping, pressure advance, and host-assisted kinematics.
- [Marlin](https://github.com/MarlinFirmware/Marlin) - The most widely deployed open-source embedded firmware for FDM 3D printers.
- [OctoPrint](https://github.com/OctoPrint/OctoPrint) - Snappy web interface for monitoring and controlling 3D printers over LAN with an extensive plugin ecosystem.
- [Mainsail](https://github.com/mainsail-crew/mainsail) - Modern responsive web UI for Klipper via Moonraker.
- [Fluidd](https://github.com/fluidd-core/fluidd) - Lightweight web interface for managing Klipper-powered 3D printers.
- [Moonraker](https://github.com/Arksine/moonraker) - Python web server providing API endpoints for Klipper web clients.

---

## Calibration, Filament & Workflow Helpers

- [Spoolman](https://github.com/Donkie/Spoolman) - Self-hosted filament spool inventory tracker that integrates with Klipper and OctoPrint.
- [Ellis' Print Tuning Guide](https://github.com/AndrewEllis93/Print-Tuning-Guide) - Community reference guide for first-layer squish, extrusion multiplier, and pressure advance tuning.
- [Teaching Tech 3D Printer Calibration](https://github.com/teachingtechYT/teachingtechYT.github.io) - Interactive browser G-code generators for flow, retraction, and temperature towers.
- [FilamentQuote](https://filamentquote.com/3d-printer-flow-rate-calculator) - Calculates volumetric flow, print speed limits and a single-wall extrusion adjustment in the browser.
- [Gridfinity Generator](https://github.com/kennetek/gridfinity-rebuilt-openscad) - Open-source parametric OpenSCAD scripts for modular Gridfinity storage bins and baseplates.

---

## 3D Model Repositories

- [Printables](https://www.printables.com/) - Large maker community library with verified print profiles, contests, and STEP/STL/3MF downloads.
- [MakerWorld](https://makerworld.com/) - Rapidly growing repository featuring ready-to-print multi-plate 3MF profiles.
- [Thingiverse](https://www.thingiverse.com/) - Long-running open repository of Creative Commons 3D-printable STL designs.
- [Thangs](https://thangs.com/) - Geometric 3D search engine indexing millions of public models across repositories.

---

## Quick Tool Comparison

| Use Case | Recommended Desktop / Open-Source | Recommended Instant Browser Tool |
| :--- | :--- | :--- |
| Convert 3MF ↔ STL | PrusaSlicer / OrcaSlicer | [MeshTooly 3MF to STL](https://meshtooly.com/3mf-to-stl) · [STL to 3MF](https://meshtooly.com/stl-to-3mf) |
| Inspect 3MF build plates | Bambu Studio / OrcaSlicer | [MeshTooly 3MF Viewer](https://meshtooly.com/3mf-viewer) · [3dviewer.net](https://3dviewer.net/) |
| Split oversized STL | PrusaSlicer Cut Tool / Blender | [MeshTooly STL Splitter](https://meshtooly.com/stl-splitter) |
| Repair broken STL mesh | MeshLab / Admesh / Blender | [MeshTooly STL Repair](https://meshtooly.com/stl-repair) |
| Parametric mechanical parts | FreeCAD / OpenSCAD / build123d | Tinkercad |
| Final slicing & G-code | OrcaSlicer / PrusaSlicer / Cura | Kiri:Moto |

---

## STL vs 3MF Quick Reference

| Property | STL (`.stl`) | 3MF (`.3mf`) |
| :--- | :--- | :--- |
| **Structure** | Raw triangle soup (no units or metadata) | ZIP-compressed XML + mesh archive |
| **File Size** | Larger (especially ASCII STL) | Significantly smaller (compressed) |
| **Units & Scale** | Ambiguous (mm vs inches assumed by slicer) | Explicitly stored inside file |
| **Multi-Part & Color** | Single undifferentiated mesh | Multiple objects, build plates, colors & slicer settings |
| **Best Used For** | Universal CAD interchange, simple single parts | Multi-color prints, multi-plate projects, compact sharing |

---

## Additional Reading

- [MeshTooly Portal (GitHub Pages)](https://meshtooly.github.io/)
- [MeshTooly Overview on Google Sites](https://sites.google.com/view/meshtooly/)
- [Free Browser Tools for 3D Printing Files — Complete Maker Guide](https://indie-web-tools.blogspot.com/2026/12/free-browser-tools-3mf-to-stl-repair-split.html)

---

## Contributing

Contributions are welcome! Please open a Pull Request with:

1. A real, working link to an open-source or free 3D printing tool.
2. A concise, neutral one-sentence description (no promotional superlatives).
3. Placement in the matching category.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this curated list.
