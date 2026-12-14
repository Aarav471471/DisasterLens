# FloodMapper — Individual Contributor Workspace

## Scope

This workspace contains a reproducible, sample-based exploration of the STURM-Flood dataset for FloodMapper. The notebook is designed to inspect the extracted dataset locally using Rasterio and visualize representative GeoTIFF samples. Model training is intentionally out of scope.

## Dataset sources

- [Kaggle — Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)
- [Original Zenodo record — Flood Dataset](https://zenodo.org/records/12748983)

Please consult the source record for licensing, citation, and download details. The STURM-Flood exploration task asks contributors to download and inspect the dataset locally.

## Notebook

Open `flood_mapping_exploration.ipynb` and:

1. Install `rasterio`, `numpy`, and `matplotlib`.
2. Download and extract STURM-Flood locally.
3. Set `DATA_ROOT` in the notebook to the extracted dataset directory.
4. Run the cells to list GeoTIFF files, inspect raster dimensions/bands/dtypes/value ranges, and visualize representative samples.
5. Record measured findings in the final notebook section.

## Reproducibility and data policy

- Raw dataset files, generated bulk data, and model weights are not committed.
- The notebook does not assume fixed file names or invent dataset statistics.
- Observations should be filled in only after running the notebook against the downloaded data.
