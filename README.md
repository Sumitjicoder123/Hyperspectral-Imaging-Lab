# Hyperspectral Data Analysis

## Overview

This repository focuses on the exploration, analysis and visualization of hyperspectral and remote sensing data using Python.

The objective is to understand different data formats, metadata structures, spectral characteristics and processing techniques, establishing a foundation for advanced hyperspectral analysis and machine learning applications.

## Data Formats

| Format | Dataset | Primary Library | Documentation |
|---|---|---|---|
| ENVI | Rice Paddy | Spectral Python | [ENVI Analysis](./ENVI/ENVI_Analysis.md) |
| MAT | Salinas | SciPy | [MAT Analysis](./MAT/MAT_Analysis.md) |
| TIFF / GeoTIFF | Elies RGB | Rasterio | [TIFF Analysis](./TIFF/TIFF_Analysis.md) |

Each directory contains its respective analysis notebook and detailed technical documentation.

---

## 1. ENVI Format

Analysis of a hyperspectral reflectance dataset containing rice paddies and a road.

- Cube dimensions: `(96, 128, 300)`
- Wavelength range: 392.10–1007.39 nm
- Interleave: BIL
- Data units: Reflectance

### Key Concepts

- Header and metadata interpretation
- BSQ, BIL and BIP interleaving
- Binary data representation
- Reflectance and wavelength extraction
- Dark and white reference correction fundamentals
- Spectral signature visualization
- RGB composite generation

[Explore ENVI Analysis](./ENVI/ENVI_Analysis.md)

---

## 2. MAT Format

Analysis of the Salinas hyperspectral agricultural dataset captured using the AVIRIS sensor.

- Cube dimensions: `(512, 217, 204)`
- Ground truth dimensions: `(512, 217)`
- Land-cover classes: 16

### Key Concepts

- MATLAB file structure
- Hyperspectral cube extraction
- Statistical analysis
- Spectral signatures and histograms
- Ground truth visualization
- Class distribution analysis
- Boolean masking
- Crop-specific spectral signatures

[Explore MAT Analysis](./MAT/MAT_Analysis.md)

---

## 3. TIFF / GeoTIFF Format

Exploration of TIFF raster data and geospatial image processing using Rasterio.

- Current dataset: Elies RGB
- Array dimensions: `(4, 2496, 3010)`
- Stored bands: 4

### Key Concepts

- TIFF and GeoTIFF file structures
- Metadata and TIFF tags
- Band-first and band-last representations
- RGB and alpha channels
- Coordinate Reference System (CRS)
- Affine transformation
- Spatial resolution
- Geographic boundaries
- NoData values
- Geospatial visualization

[Explore TIFF Analysis](./TIFF/TIFF_Analysis.md)

---

## Technologies Used

| Library | Purpose |
|---|---|
| NumPy | Multidimensional array processing |
| Pandas | Data analysis |
| Matplotlib | Image and spectral visualization |
| Seaborn | Statistical visualization |
| Spectral Python | ENVI data processing |
| SciPy | MATLAB file processing |
| Rasterio | Geospatial raster processing |
| Tifffile | TIFF data and metadata inspection |
| Jupyter Notebook | Interactive experimentation |

---

## Repository Structure

```text
HyperspectralDataAnalysis/
├── ENVI/
│   ├── ENVI_Analysis.ipynb
│   └── ENVI_Analysis.md
│
├── MAT/
│   ├── MAT_Analysis.ipynb
│   └── MAT_Analysis.md
│
├── TIFF/
│   ├── TIFF_Analysis.ipynb
│   └── TIFF_Analysis.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## General Analysis Pipeline

```mermaid
flowchart TD
    A[Input Dataset] --> B{File Format}
    B --> C[ENVI]
    B --> D[MAT]
    B --> E[TIFF]
    C --> F[Spectral Python]
    D --> G[SciPy]
    E --> H[Rasterio]
    F --> I[Metadata Extraction]
    G --> I
    H --> I
    I --> J[NumPy Array]
    J --> K[Data Quality Assessment]
    K --> L[Statistical Analysis]
    L --> M[Visualization]
    M --> N[Spectral and Spatial Analysis]
    N --> O[Preprocessing]
    O --> P[Machine Learning]
```

---

## Installation

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn spectral scipy rasterio tifffile jupyter
```

Alternatively:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to the corresponding format directory to explore its analysis notebook and documentation.

---

## Research Roadmap

| Phase | Topic | Status |
|---|---|---|
| 1 | Hyperspectral imaging fundamentals | Completed |
| 2 | ENVI format analysis | Completed |
| 3 | MAT format analysis | Completed |
| 4 | TIFF and GeoTIFF analysis | In Progress |
| 5 | Spectral signature comparison | Upcoming |
| 6 | Spectral preprocessing and noise reduction | Upcoming |
| 7 | Vegetation spectral characteristics | Upcoming |
| 8 | Spectral indices | Upcoming |
| 9 | Spectral similarity measurements | Upcoming |
| 10 | Principal Component Analysis | Upcoming |
| 11 | Hyperspectral image classification | Upcoming |
| 12 | Unified hyperspectral processing pipeline | Upcoming |

---

## Future Scope

The long-term objective is to develop a unified hyperspectral processing pipeline supporting multiple data formats, spectral preprocessing, vegetation analysis, material identification, dimensionality reduction and machine learning-based classification.

Potential applications include precision agriculture, crop monitoring, remote sensing and environmental analysis.

---

## Dataset Acknowledgements

- Rice Paddy Hyperspectral Dataset — Precisometer
- Salinas Hyperspectral Dataset — AVIRIS
- Elies RGB Dataset

Dataset ownership and usage remain subject to their respective licensing conditions.

---

## Project Status

**Active Research and Development**

This repository is continuously updated with new concepts, technical documentation, practical experiments and research findings.