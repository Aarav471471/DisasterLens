# FloodMapper Workspace — Suddokusnake

Individual contributor workspace for **DisasterLens — FloodMapper**, satellite-based flood detection and mapping.

## Dataset Source

This workspace uses the **Sen1Floods11** dataset: georeferenced Copernicus Sentinel-1 SAR (VV/VH) and Sentinel-2 multispectral imagery paired with hand-labeled surface water and flood extent segmentation masks across global flood events.

- Repository: https://github.com/cloudtostreet/Sen1Floods11
- Secondary reference: **WorldFloods (ML4Floods)** — https://github.com/spaceml-org/ml4floods

Raw GeoTIFF data and trained model weights stay local and are not committed here.

## Planned Approach

1. **Preprocessing.** Load local Sentinel-1/Sentinel-2 tiles and ground-truth masks, mask out invalid/cloudy pixels, normalize backscatter and band intensities, and create reproducible train / validation / test splits.
2. **Exploratory analysis.** Inspect tile dimensions, band counts, and flood vs. non-flood pixel class balance, then visualize sample SAR/optical tiles alongside their binary flood masks.
3. **Baseline.** Train pixel-level **Random Forest** and **SVM** classifiers on spectral/backscatter features plus **NDWI** and **MNDWI** water indices as an interpretable reference before moving to a **U-Net** segmentation architecture.
4. **Evaluation.** Report per-class **IoU (Jaccard Index)** and **Dice / F1 score** on the held-out split, since overall pixel accuracy masks poor recall on the minority flood class.

## Notebook

`flood_mapping.ipynb` sets up band normalization, NDWI/MNDWI water-index computation, and Random Forest / SVM baseline evaluation scaffolds ready to run on local tiles.
