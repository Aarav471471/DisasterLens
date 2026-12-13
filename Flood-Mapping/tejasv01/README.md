# FloodMapper — Proposed Approach

**Contributor:** Tejasv Lata (`tejasv01`)  
**Project:** DisasterLens (OpenCode IIITA)  
**Task:** Issue #1 — Individual Contributor Workspace Setup  

## Overview
FloodMapper focuses on identifying flooded areas from aerial or satellite images. As a beginner to machine learning and computer vision, my goal is to start with a simple, easy-to-follow workflow that learns to separate **flooded pixels** from **non-flooded pixels** step by step.

## Dataset Source
Since I am starting from scratch, I plan to use an open, beginner-friendly flood dataset once the task guidelines are finalized (without uploading any raw data files to this repo):
- **Flood Area Segmentation Dataset (Kaggle):** Contains aerial/satellite images paired with black-and-white flood masks, making it straightforward to load and visualize while learning.
- **Sen1Floods11:** A public satellite flood dataset that can be explored once the basic pipeline is working.

## My Step-by-Step Approach
1. **Explore the Images and Masks:** Load a small batch of images and their matching flood masks in Python to check image sizes, color channels, and how much of each image is flooded.
2. **Basic Data Preparation:** Resize images to a uniform size, normalize pixel values, and split the dataset into training (learning) and validation (testing) sets.
3. **Build a Simple Baseline Model:** Start with a standard beginner image-segmentation tutorial (such as a basic U-Net) to train a simple first model that predicts flooded regions.
4. **Evaluate and Improve:** Compare the model's predicted flood masks against the actual masks using overlap accuracy metrics (like IoU / Dice score) and visually inspect where the model gets confused.

## Workspace Structure
```text
Flood-Mapping/tejasv01/
├── floodmapper.ipynb
└── README.md
