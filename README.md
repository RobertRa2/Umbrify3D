# Umbrify 3D: Shadow Projection Lamp Generator

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-000000?logo=threedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/source%20code-private-lightgrey)

**Umbrify 3D** is a full-stack web application and geometry engine that turns any 2D photo or silhouette into **4 watertight, 3D-printable lamp walls**. When a small LED is placed inside the assembled lamp, the walls cast the original silhouette as a sharp shadow on the surrounding wall. It combines an **AI Photo-to-Silhouette Extractor** with an interactive **3D Lamp Configurator** that exports ready-to-print STL files, designed to dock onto a standard LED base enclosure.

> **Note:** This repository is a project showcase. The source code is private.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [How It Works (Optical Geometry)](#how-it-works-optical-geometry)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Workflow](#workflow)
- [Default Hardware Specifications](#default-hardware-specifications)
- [Export Formats](#export-formats)
- [3D Printing Recommendations](#3d-printing-recommendations)
- [Acknowledgements](#acknowledgements)
- [License & Contact](#license--contact)

---

## Overview

Projection lamps hide a shadow image inside a set of perforated walls. Designing the perforations by hand is tedious, because every point on the wall has to account for the position of the light source. Umbrify 3D automates the whole process:

1. Extract a clean silhouette from a regular photo using neural background removal.
2. Compute, for every point of each wall, whether light should pass through or be blocked, using reverse-perspective raycasting.
3. Generate manifold, printable STL meshes with mounting holes, guide ribs and a switch cutout.
4. Preview the final shadow in real time in a 3D simulation before printing anything.

---

## Key Features

### 1. AI Photo-to-Silhouette Extractor

- **Neural background removal** powered by ONNX Runtime, with 3 selectable models: `isnet` (1024×1024 HD, default), `silueta` (320×320, fast) and `u2net` (320×320, standard).
- **Render modes:**
  - **Solid Silhouette**: clean, high-contrast cutout, recommended for projection lamps.
  - **Artistic Stencil**: preserves internal luminance details with a configurable detail level.
  - **Outline Only**: Canny edge contour extraction.
- **Interactive retouch editor**: brush and eraser for refining the AI mask, undo/redo history, zoom and pan, and an original-photo overlay.
- **Before / After comparison slider** for a real-time split-screen preview.
- **Flexible input**: paste from the clipboard (`Ctrl+V`), upload JPG/PNG/WEBP, or try built-in samples.

### 2. Reverse-Perspective 3D Lamp Configurator

- **Interactive frame placement**: drag, resize, zoom and pan over the silhouette to position the lamp footprint and projection rays.
- **Additive base architecture**: a dedicated **20 mm solid mounting base** houses all mechanical features, so **nothing is subtracted from the optical shadow projection**. The shadow-casting cutouts start right after the base, which preserves fine details and keeps close silhouette features from merging.
- **Real-time 3D simulation (Three.js)**:
  - Orbit camera with Front, Perspective and Top presets.
  - Exploded assembly view and a toggleable base enclosure preview.
  - High-resolution **2048×2048 sub-pixel shadow projection** on a virtual wall, with LED on/off, brightness and room-light controls.
- **2D unfolded panel inspector**: SVG preview of the Top, Bottom, Left and Right walls with contours, M3 countersunk holes, center guide ribs and switch cutouts, with per-panel STL/SVG downloads.
- **Bilingual UI**: instant Romanian (`RO`) / English (`EN`) switcher.

---

## How It Works (Optical Geometry)

A point-source LED sits at $(l_x, l_y, z_L)$ inside the lamp housing. Each light ray passing through a point $(x_p, y_p, v)$ on a lateral wall hits the virtual wall plane ($Z = 0$) at $(X_w, Y_w)$:

$$t = \frac{z_{\text{focal}}}{z_{\text{focal}} - v_{\text{rel}}}, \quad v_{\text{rel}} = v - \text{baseHeight}$$

$$X_w = l_x + t \cdot (x_p - l_x), \quad Y_w = l_y + t \cdot (y_p - l_y)$$

Where:

- `baseHeight` (`20 mm` by default) is the solid lower sleeve that docks into the enclosure.
- $z_{\text{focal}} = \text{ledZ} - \text{baseHeight}$ (`55 mm` by default).

For every grid cell on each wall (sampled at `0.25 mm`), the projected coordinate $(X_w, Y_w)$ is mapped back to a pixel of the target silhouette:

- **Dark pixels** become solid plastic, blocking light and forming the shadow.
- **Light or transparent pixels** become open cutouts, letting light through.

The binary grid is converted into closed vector loops with **Marching Squares** and Douglas-Peucker simplification (`0.08 mm` tolerance), then triangulated into watertight manifold meshes with **Earcut**, including inner holes and generated tunnel walls.

---

## Architecture & Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, Lucide Icons |
| **3D & Geometry** | Three.js (`OrbitControls`, `STLLoader`), custom Marching Squares, `earcut` |
| **AI Backend** | Python 3.12, FastAPI, Uvicorn, ONNX Runtime (CPU), OpenCV, Pillow, NumPy |
| **Tooling** | Standalone Python CLI for headless STL generation, Windows launcher script |

The frontend handles the interactive configurator, the 3D simulation and the STL export entirely in the browser. The Python backend exposes a small REST API for AI background removal, mask re-rendering and SVG vectorization.

---

## Workflow

1. **Extract a silhouette (or skip).** Upload or paste a photo, choose an AI model and render mode, and refine the mask in the retouch editor. Skip this step if you already have a clean black-on-white silhouette.
2. **Position the lamp frame** over the silhouette.
3. **Tune the geometry:** box size, wall thickness, LED distance, base height, guide ribs, M3 holes and switch placement.
4. **Simulate and inspect** in the 3D view or the 2D unfolded panels.
5. **Export STL files** in the print layout of your choice.

---

## Default Hardware Specifications

The default parameters are calibrated for a 1:1 sleeve fit over a `114 × 144 × 20 mm` open base enclosure:

| Parameter | Default | Description |
| --- | --- | --- |
| `boxWidth` | `114 mm` | Inner width (matches the enclosure's outer width) |
| `boxHeight` | `144 mm` | Inner length (matches the enclosure's outer length) |
| `baseHeight` | `20.0 mm` | Solid mounting sleeve at the bottom of each wall |
| `shadowDepth` | `56.0 mm` | Height of the shadow-casting section |
| `boxDepth` | `76.0 mm` | Total wall height (`baseHeight + shadowDepth`) |
| `ledZ` | `75.0 mm` | LED height (`20 mm` base + `55 mm` focal distance) |
| `wallThickness` | `3.0 mm` | Wall thickness |
| `guideRib` | `2.0 × 1.9 × 19.5 mm` | Center inner alignment rib |
| `mountingHoles` | `Ø 3.0 mm` (CSK `Ø 6.0 mm`) | Two M3 holes per wall, `10 mm` from the base |
| `switchCutout` | `14.5 × 19.5 mm` | KCD1 rocker switch cutout on the left wall |

---

## Export Formats

- **Monolith 4 Walls:** all walls assembled upright as a single-piece print.
- **All-in-One Build Plate:** all walls laid flat in a cross layout.
- **Individual wall STLs:** Top, Bottom, Left and Right.
- **Front bezel frame:** structural front rim.
- **Base enclosure:** reference base STL.
- **SVG panel outlines:** 2D vector outlines for laser cutting or inspection.
- **Configuration JSON:** saves the current lamp geometry parameters.

---

## 3D Printing Recommendations

- **Material:** opaque dark or matte black PLA/PETG to prevent light bleed.
- **Layer height:** `0.16 – 0.20 mm` for smooth shadow edges and clean screw holes.
- **Infill / perimeters:** `100%` infill or `3+` perimeters so no light leaks through infill gaps.
- **Orientation:** the flat build plate layout needs no supports. The Monolith prints upright on its flat base, with tree supports only for large floating overhangs.
- **Light source:** a small point-source LED (single COB or high-power SMD) for maximum shadow sharpness.

---

## Acknowledgements

- [rembg](https://github.com/danielgatis/rembg) for the packaged ONNX model weights.
- [U²-Net](https://github.com/xuebinqin/U-2-Net) and [DIS / ISNet](https://github.com/xuebinqin/DIS) for the background-removal architectures.
- [Three.js](https://threejs.org/), [Earcut](https://github.com/mapbox/earcut), [OpenCV](https://opencv.org/) and [FastAPI](https://fastapi.tiangolo.com/).

---

## License & Contact

© 2026 Daniel-Robert Rădoi. All rights reserved. The source code is private and is not licensed for reuse.

**Author:** Daniel-Robert Rădoi, [@RobertRa2](https://github.com/RobertRa2)
