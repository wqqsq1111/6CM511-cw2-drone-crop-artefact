# 6CM511‑CW2‑Technical‑Artefact
Technical artefact for University of Derby Module **6CM511 Modelling and Evaluating Emerging Technologies**, Coursework 2.

## Project Overview
This Jupyter notebook simulates crop‑health monitoring workflow for **5G‑Connected Multispectral Drones for Real‑Time Crop Analysis and Yield Optimisation (CW1 case‑study)**.
It simulates multispectral sensor input, calculates NDVI and NDRE vegetation indices and performs field management‑zone partitioning for precision‑agriculture variable‑rate application.

> Student Number100722292
> Assessment: CW2 70% component, technical‑artefact deliverable.

## Repository Contents
- `cw2_ndvi_ndre_artefact.ipynb` : main Python Jupyter‑notebook source‑code
- README.md: project documentation

## Dependencies
The notebook installs required libraries on first run inside Google Colab / JupyterLite runtime:
- `rasterio` — geospatial raster processing
- `numpy` — numerical array calculation
- `matplotlib` — plotting heat‑map visualisations

## How‑to‑Reproduce
1. Open `cw2_ndvi_ndre_artefact.ipynb` in **JupyterLite or Google Colab**
2. Run all cells sequentially top‑to‑bottom
3. Outputs generated:
   - Console printed percentage statistics for each crop‑stress zone
   - Figure output: NDVI heat‑map, NDRE heat‑map, field management‑zoning map
   - Output image file `crop_zoning_output.png` saved locally within runtime

> A 2‑3‑minute screen‑recording demo video of full notebook execution is submitted as part of CW2 assessment (shown during presentation).

## Artefact Limitations (critical for academic marking)
1. This prototype uses **simulated multispectral bands**, not real drone or downloaded Sentinel‑2 TIFF imagery. Synthetic data ensures full reproducibility without large external dataset downloads.
2. Vegetation indices NDVI / NDRE act **only as proxy indicators for crop stress**. They cannot diagnostically distinguish water‑stress, nutrient deficiency or plant disease, matching analysis discussed within CW1 poster.
3. Spatial resolution of simulation does not match centimetre‑level real drone capture; it replicates logical workflow of on‑board edge‑processing discussed in CW1 bandwidth analysis.

## Reference
Guebsi, R., et al., 2024. Multispectral UAV sensing for yield optimisation: scale‑dependent cost‑benefit analysis. *Biosystems Engineering*.
