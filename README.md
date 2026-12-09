# Spatial Boundary Mapping & Geometric Analysis: Great Pyramid of Giza (Khufu)

![Great Pyramid of Giza QGIS Map](giza.png)

## Overview
Digital documentation and spatial geometry analysis of the Great Pyramid of Giza using open-source Geographic Information Systems (**QGIS**), bridging Artificial Intelligence & Machine Learning (AIML) with **Digital Archaeology**.

## Methodology
1. **Satellite Base Layer:** Loaded high-resolution Google Hybrid satellite imagery via XYZ Tiles in QGIS (`EPSG:3857` Web Mercator).
2. **Vector Digitization:** Created a polygon vector layer (`Great_Pyramid_Giza`) and digitized the base footprint of the Great Pyramid of Khufu.
3. **Spatial Geometry Calculation:** Used the QGIS Field Calculator (`$area` and `$perimeter`) to compute base dimensions.

## Results
* **Estimated Base Area:** `50,714.18 m²` (~95.6% accuracy vs. real-world ~53,056 m²)
* **Estimated Perimeter:** `901 m` (vs. real-world ~921 m)

## Tools Used
* **QGIS** (Vector Digitization, Symbology, Field Calculator)
* **Google Hybrid Satellite Imagery** (Remote Sensing Reference)
