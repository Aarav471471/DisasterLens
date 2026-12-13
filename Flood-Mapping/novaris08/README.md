# FloodMapper – Flood Mapping Workspace

## 1. Introduction

This workspace is created as part of the FloodMapper project under DisasterLens.

The objective is to explore satellite imagery and develop techniques for detecting and mapping flood-affected regions using remote sensing and machine learning.

## 2. Proposed Approach

My proposed approach consists of the following steps:

### Step 1: Dataset Collection and Exploration
- Explore publicly available flood-related satellite imagery.
- Understand the structure, metadata, and annotations of the dataset.
- Identify satellite images and their corresponding flood masks.

### Step 2: Data Preprocessing
- Load and inspect satellite images.
- Handle missing or invalid pixel values.
- Normalize image bands where required.
- Prepare input images and corresponding segmentation masks.

### Step 3: Exploratory Data Analysis
- Visualize satellite images.
- Examine flood and non-flood regions.
- Analyze the distribution of flood-affected pixels.
- Compare satellite imagery with ground-truth masks.

### Step 4: Flood Detection and Segmentation
Initially, I plan to experiment with the following approaches:

- Random Forest for baseline flood classification.
- Support Vector Machine (SVM) for pixel-level classification.
- U-Net for semantic segmentation of flood-affected regions.

### Step 5: Model Evaluation
The models will be evaluated using the following metrics:

- Precision
- Recall
- F1-score
- Intersection over Union (IoU)

### Step 6: Visualization
Visualize the original satellite images, ground-truth flood masks, and predicted flood regions to understand the performance of the models.

## 3. Dataset Source

The initial dataset exploration will focus on the **STURM-Flood Dataset**.

- Dataset: https://doi.org/10.5281/zenodo.12748983
- GitHub Repository: https://github.com/STURM-WEO/STURM-Flood
- Satellite Data: Sentinel-1 and Sentinel-2
- Ground Truth: Flood extent annotations and reference masks.

The dataset will be downloaded separately for experimentation. Large datasets and trained model weights will not be uploaded to this repository.

## 4. Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Rasterio
- Scikit-learn
- TensorFlow / Keras

## 5. Expected Outcome

The expected outcome is to develop an experimental workflow for identifying flood-affected regions from satellite imagery and visualizing the resulting flood extent maps.

## 6. Current Status

Initial contributor workspace setup. Dataset exploration, preprocessing, model development, and evaluation will be added progressively.

---

**Contributor:** novaris08  
**Project:** DisasterLens – FloodMapper
