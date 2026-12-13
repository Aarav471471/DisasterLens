# FloodMapper — PRAVIN-952006

## Objective
Build a reproducible satellite-imagery flood detection and pixel-level segmentation pipeline for **DisasterLens / FloodMapper**, combining spectral/SAR physical baselines with deep segmentation models.

## Dataset Source
No datasets or model weights are committed to this repository. Local experiments load data from the official module sources listed in `Flood-Mapping/README.md`:
- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source:** [Zenodo – Flood Dataset](https://zenodo.org/records/12748983)

## Planned Methodology

### 1. Exploratory Data Analysis & QA
- Inspect spatial dimensions, band ordering, nodata masks, and pixel intensity distributions across Sentinel-1 (SAR) and Sentinel-2 (optical) tiles.
- Quantify flood vs. background pixel imbalance per tile and per flood event.
- Verify alignment between imagery tiles and ground-truth water masks.

### 2. Preprocessing & Leakage-Free Splits
- **SAR (Sentinel-1):** Convert linear backscatter to decibels (dB), apply speckle filtering (Lee/median), clip extreme percentiles, and standardize per channel; compute VV/VH cross-polarization ratio.
- **Optical (Sentinel-2):** Compute Normalized Difference Water Index (`NDWI = (Green - NIR) / (Green + NIR)`) and Modified NDWI (`MNDWI = (Green - SWIR) / (Green + SWIR)`).
- **Splitting Strategy:** Group train/validation/test splits strictly by geographic region / flood event to prevent spatial data leakage.

### 3. Reference Baselines
- **SAR Baseline:** Adaptive thresholding (Otsu / Sauvola) on VV backscatter in dB.
- **Optical Baseline:** Threshold sweep on NDWI / MNDWI channels.
- **Classical ML Baseline:** Random Forest / LightGBM trained on per-pixel band statistics and local texture features.

### 4. Deep Segmentation Pipeline
- Train a lightweight **U-Net** (and compare with a pretrained encoder backbone) using combined **Focal + Dice loss** to handle severe class imbalance.
- Apply geometric augmentations (random flips, 90° rotations) that preserve radiometric meaning.

### 5. Evaluation & Error Analysis
- Track **Water IoU**, **F1-score**, **Precision**, and **Recall** on held-out flood events.
- Visualize predicted flood extents alongside ground truth and error maps (false positives from urban/terrain shadows vs. false negatives under canopy).

## Workspace Contents
- `README.md` — Experimental plan and dataset references.
- `flood_mapping.ipynb` — Starter notebook with configuration, data-loading utilities, spectral/SAR feature helpers, and evaluation metrics.
