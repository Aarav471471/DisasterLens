# FloodMapper Workspace - NotAditya01

## Planned Approach
1. **Data check & preprocessing:** Inspect satellite image dimensions, color channels, masks, and class balance locally before training.
2. **Baseline classification:** Start with a simple CNN / transfer-learning baseline to separate flood and non-flood scenes.
3. **Segmentation experiments:** Move to a U-Net style model to map flooded regions and compare IoU / Dice / F1 metrics.
4. **Visualization:** Plot predictions alongside ground truth masks to inspect false positives (shadows, dark water bodies).

## Dataset Source
Using the dataset documented in `Flood-Mapping/README.md`:
- **Kaggle:** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- **Original Source:** [Zenodo - Flood Dataset](https://zenodo.org/records/12748983)

No raw datasets or model weights are stored in this repository.
