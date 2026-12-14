# FloodMapper Workspace — `@Suddokusnake`

Part of the **DisasterLens** open-source initiative for data-driven natural disaster detection, mapping, and geospatial analysis.

## Objective
Build a reproducible, end-to-end satellite imagery pipeline to classify and segment flooded vs. non-flooded regions—progressing from classical machine learning baselines on spectral indices to pixel-level deep learning segmentation.

## Planned Technical Approach
1. **Satellite Imagery Preprocessing & Feature Engineering:**
   - Load multi-band optical/SAR imagery (Sentinel-1 VV/VH backscatter and Sentinel-2 multispectral bands) alongside binary water ground-truth masks.
   - Normalize band intensities, handle cloud/shadow artifacts, and engineer domain-specific spectral water indices:
     - **NDWI** (Normalized Difference Water Index): `(Green - NIR) / (Green + NIR)`
     - **MNDWI** (Modified NDWI): `(Green - SWIR) / (Green + SWIR)`
2. **Classical Machine Learning Baselines (Pixel-Wise Classification):**
   - Extract per-pixel spectral vectors and texture features to train and benchmark **Random Forest** and **Support Vector Machine (SVM)** classifiers.
3. **Deep Learning Semantic Segmentation:**
   - Train a **U-Net** segmentation model (with Dice + Binary Cross-Entropy loss) on spatial image patches to capture contextual flood boundaries.
4. **Evaluation & Flood Map Visualization:**
   - Compare models using **Intersection over Union (IoU / Jaccard Index)**, **Dice Score (F1)**, **Precision**, and **Recall**.
   - Generate side-by-side overlays comparing RGB/SAR inputs, ground-truth masks, and predicted flood extent maps.

## Dataset Source
- **Primary Dataset:** [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11) — A public georeferenced benchmark dataset of Copernicus Sentinel-1 (SAR) and Sentinel-2 (multispectral) imagery with hand-labeled surface water and flood extent masks across global flood events.
- **Secondary Reference:** [WorldFloods / Copernicus EMS](https://github.com/spaceml-org/ml4floods) rapid mapping flood polygons.
- *Storage Policy:* Raw GeoTIFF imagery and trained model weights are kept locally/externally and are excluded from version control.

## Workspace Contents
- `flood_mapping.ipynb` — Exploratory data analysis, NDWI/spectral feature extraction, Random Forest / SVM baseline pipeline, U-Net architecture scaffold, and IoU evaluation utilities.
- `README.md` — Methodology, model roadmap, and dataset documentation.
