# Hyperspectral Data Analysis Using MAT Format

## 1. Introduction

The `.mat` file format is a MATLAB data storage format commonly used in scientific research, numerical computing, remote sensing and hyperspectral imaging.

It supports the storage of multidimensional arrays, matrices, structures and multiple named variables within a single file.

Unlike the ENVI format, which generally consists of a header file and a binary data file, the MAT format can store data and additional variables within a single file.

Python libraries such as SciPy and h5py can be used to access MATLAB files, depending on their format version.

---

## 2. Dataset — Salinas

The Salinas dataset is a widely used hyperspectral remote sensing dataset containing agricultural fields and different land-cover classes.

The dataset was captured using the AVIRIS (Airborne Visible/Infrared Imaging Spectrometer) sensor over Salinas Valley, California.

### Dataset Files

| File | Shape | Description |
|---|---|---|
| Salinas.mat | (512, 217, 224) | Original hyperspectral cube |
| Salinas_corrected.mat | (512, 217, 204) | Hyperspectral cube after removing 20 water-absorption bands |
| Salinas_gt.mat | (512, 217) | Ground truth class labels |

### Dataset Specifications

| Parameter | Value |
|---|---|
| Spatial rows | 512 |
| Spatial columns | 217 |
| Original spectral bands | 224 |
| Retained spectral bands | 204 |
| Total spatial pixels | 111,104 |
| Total retained spectral measurements | 22,665,216 |
| Number of labelled classes | 16 |
| Sensor | AVIRIS |

---

## 3. Required Python Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from scipy.io import loadmat
```

### Purpose of Each Library

| Library | Purpose |
|---|---|
| NumPy | Numerical operations and multidimensional array processing |
| Pandas | Tabular data analysis |
| Matplotlib | Image and spectral visualization |
| Seaborn | Statistical visualization |
| SciPy | Reading MATLAB files |

---

## 4. Loading MAT Files

The `loadmat()` function from SciPy is used to load MATLAB data files.

```python
data = loadmat("Salinas_corrected.mat")
gt_data = loadmat("Salinas_gt.mat")
```

Unlike the ENVI loader from Spectral Python, `loadmat()` returns a Python dictionary.

```python
print(type(data))
print(data.keys())
```

Expected keys:

```text
__header__
__version__
__globals__
salinas_corrected
```

### Understanding the Keys

| Key | Description |
|---|---|
| `__header__` | General information about the MATLAB file |
| `__version__` | MAT file format version information |
| `__globals__` | Information about global MATLAB variables |
| `salinas_corrected` | Actual hyperspectral data |
| `salinas_gt` | Ground truth data in the corresponding GT file |

MAT files do not necessarily contain detailed sensor information, wavelengths, measurement units or calibration parameters.

---

## 5. Extracting the Hyperspectral Cube

```python
cube = data["salinas_corrected"]

print("Shape:", cube.shape)
print("Dimensions:", cube.ndim)
print("Data Type:", cube.dtype)
print("Total Elements:", cube.size)
```

Expected shape:

```text
(512, 217, 204)
```

The three dimensions represent:

```text
Hyperspectral Cube
        |
        |-- Axis 0: Spatial rows (512)
        |-- Axis 1: Spatial columns (217)
        |-- Axis 2: Spectral bands (204)
```

Each spatial pixel contains 204 spectral measurements.

### Accessing Hyperspectral Data

```python
# All spectral measurements of a particular pixel
cube[20, 30, :]

# All spatial pixels of a particular spectral band
cube[:, :, 50]

# A particular spectral measurement of a pixel
cube[20, 30, 50]

# Extracting a spatial region
cube[10:50, 20:60, :]
```

---

## 6. Statistical Analysis

Statistical analysis helps understand the numerical characteristics and quality of the hyperspectral dataset.

```python
print("Minimum:", np.nanmin(cube))
print("Maximum:", np.nanmax(cube))
print("Mean:", np.nanmean(cube))
print("Median:", np.nanmedian(cube))
print("Standard Deviation:", np.nanstd(cube))
print("NaN Values:", np.isnan(cube).sum())
print("Negative Values:", np.sum(cube < 0))
```

### Statistical Parameters

| Parameter | Purpose |
|---|---|
| Minimum | Identifies the lowest measurement |
| Maximum | Identifies the highest measurement |
| Mean | Calculates the average measurement |
| Median | Identifies the central measurement |
| Standard deviation | Measures numerical variability |
| NaN count | Identifies missing or invalid measurements |
| Negative count | Identifies negative measurements for further investigation |

### Important Observation

Unlike the previously studied ENVI dataset, the MAT file may not explicitly specify whether its measurements represent DN, radiance, reflectance or scaled physical quantities.

Measurement units cannot be reliably determined solely from the data type or numerical range.

The dataset documentation must be consulted before interpreting these values physically.

---

## 7. Extracting the Spectrum of a Pixel

A pixel spectrum represents the spectral measurements associated with a particular spatial location.

```python
spectrum = cube[0, 0, :]

print(spectrum)
print(spectrum.shape)
```

Expected shape:

```text
(204,)
```

### Visualizing the Pixel Spectrum

```python
bands = np.arange(1, cube.shape[2] + 1)

plt.figure(figsize=(12, 5))

plt.plot(bands, spectrum)

plt.xlabel("Band Number")
plt.ylabel("Spectral Measurement")
plt.title("Spectrum of Pixel (0,0)")
plt.grid()

plt.show()
```

### Interpretation

The spectral plot shows how the measurement of a particular pixel varies across different spectral bands.

Different materials may exhibit different spectral patterns because of their physical and chemical properties.

Since verified wavelength metadata has not been established for this file, band numbers are used instead of wavelengths.

---

## 8. Histogram of Spectral Measurements

A histogram represents the frequency distribution of numerical measurements.

```python
plt.figure(figsize=(10, 5))

sns.histplot(x=spectrum, bins=20, kde=True)

plt.xlabel("Spectral Measurement")
plt.ylabel("Number of Spectral Bands")
plt.title("Distribution of Spectral Measurements")

plt.show()
```

### Understanding the Axes

- X-axis: Spectral measurement values.
- Y-axis: Number of spectral bands whose measurements fall within a particular interval.

### Parameters

| Parameter | Description |
|---|---|
| `x=spectrum` | Input spectral measurements |
| `bins=20` | Divides the measurement range into 20 intervals |
| `kde=True` | Displays a smooth estimate of the distribution |

### Histogram vs Spectral Signature

| Feature | Histogram | Spectral Signature |
|---|---|---|
| X-axis | Measurement values | Band number or wavelength |
| Y-axis | Frequency | Spectral measurement |
| Preserves spectral order | No | Yes |
| Shows numerical distribution | Yes | Indirectly |
| Helps identify absorption features | No | Yes, with appropriate spectral metadata |
| Useful for statistical analysis | Yes | Yes |

A histogram loses the relationship between measurements and their corresponding spectral bands. Therefore, spectral signatures are generally more informative for material identification.

---

## 9. Visualizing Individual Spectral Bands

A single spectral band can be represented as a two-dimensional grayscale image.

```python
band = 50

plt.imshow(cube[:, :, band], cmap="gray")

plt.colorbar(label="Spectral Measurement")
plt.title(f"Spectral Band {band + 1}")

plt.show()
```

The extracted array has the shape:

```text
(512, 217)
```

Each pixel represents the measurement at the selected spectral band.

Brighter pixels represent higher numerical measurements within the selected display range.

### Comparing Multiple Spectral Bands

```python
fig, ax = plt.subplots(1, 4, figsize=(16, 6))

bands = [10, 50, 100, 150]

for i, band in enumerate(bands):

    ax[i].imshow(cube[:, :, band], cmap="gray")
    ax[i].set_title(f"Band {band + 1}")

plt.tight_layout()
plt.show()
```

Different spectral bands can reveal different spatial features of the same geographical region.

For quantitative brightness comparisons, the images should use a consistent display range rather than independent automatic scaling.

---

## 10. Understanding Ground Truth

Ground truth represents reference information about the actual class assigned to labelled pixels.

The `Salinas_gt.mat` file contains a two-dimensional array of class labels rather than spectral measurements.

```python
gt = gt_data["salinas_gt"]

print("Shape:", gt.shape)
print("Data Type:", gt.dtype)
print("Unique Classes:", np.unique(gt))
```

Expected shape:

```text
(512, 217)
```

### Hyperspectral Cube vs Ground Truth

| Feature | Hyperspectral Cube | Ground Truth |
|---|---|---|
| Shape | (512, 217, 204) | (512, 217) |
| Dimensions | 3 | 2 |
| Information | Spectral measurements | Class labels |
| Purpose | Feature extraction | Class identification |
| Machine learning role | Input features (X) | Target labels (y) |

### Relationship Between Both Files

For a particular pixel:

```python
spectrum = cube[20, 30, :]
label = gt[20, 30]
```

The hyperspectral cube provides the spectral measurements of that pixel, while the ground truth provides its assigned class label.

Both arrays represent the same spatial scene.

---

## 11. Salinas Ground Truth Classes

| Label | Class Name |
|---|---|
| 0 | Unlabelled |
| 1 | Broccoli green weeds 1 |
| 2 | Broccoli green weeds 2 |
| 3 | Fallow |
| 4 | Fallow rough plow |
| 5 | Fallow smooth |
| 6 | Stubble |
| 7 | Celery |
| 8 | Grapes untrained |
| 9 | Soil vineyard develop |
| 10 | Corn senesced green weeds |
| 11 | Lettuce romaine 4 weeks |
| 12 | Lettuce romaine 5 weeks |
| 13 | Lettuce romaine 6 weeks |
| 14 | Lettuce romaine 7 weeks |
| 15 | Vineyard untrained |
| 16 | Vineyard vertical trellis |

Class 0 represents unlabelled pixels. It does not necessarily represent empty land or the absence of vegetation.

---

## 12. Ground Truth Visualization

```python
from matplotlib.colors import BoundaryNorm

cmap = plt.get_cmap("tab20", 17)
norm = BoundaryNorm(np.arange(-0.5, 17.5, 1), cmap.N)

plt.figure(figsize=(8, 10))

plt.imshow(gt, cmap=cmap, norm=norm)

plt.colorbar(ticks=np.arange(17), label="Class Label")
plt.title("Salinas Ground Truth")

plt.show()
```

Each colour represents a different land-cover class.

These colours are artificially assigned for visualization and do not represent the actual RGB colours of the crops.

---

## 13. Class Distribution Analysis

Class distribution analysis determines the number of pixels belonging to each class.

```python
labels, counts = np.unique(gt, return_counts=True)

df = pd.DataFrame({
    "Class": labels,
    "Pixel Count": counts
})

df["Percentage"] = (
    df["Pixel Count"] / gt.size
) * 100

print(df)
```

### Visualizing Class Distribution

```python
plt.figure(figsize=(12, 5))

sns.barplot(data=df, x="Class", y="Pixel Count")

plt.xlabel("Class Label")
plt.ylabel("Number of Pixels")
plt.title("Salinas Class Distribution")

plt.show()
```

### Analysing Labelled Pixels Only

```python
labelled_df = df[df["Class"] != 0].copy()

labelled_df["Labelled Percentage"] = (
    labelled_df["Pixel Count"] /
    labelled_df["Pixel Count"].sum()
) * 100
```

This analysis helps identify class imbalance, which is an important consideration when training machine learning models.

---

## 14. Boolean Masking

Boolean masking is used to identify pixels belonging to a particular class.

For example, class 7 represents celery.

```python
mask = gt == 7

print(mask.shape)
print(mask.dtype)
```

The resulting array contains Boolean values:

- `True`: Pixel belongs to celery.
- `False`: Pixel does not belong to the labelled celery class.

### Visualizing the Mask

```python
plt.imshow(mask, cmap="gray")

plt.title("Celery Mask")

plt.show()
```

### Counting Pixels

```python
celery_count = np.sum(mask)

print("Celery Pixels:", celery_count)
```

Boolean masking allows specific agricultural regions to be extracted without manually identifying their spatial coordinates.

---

## 15. Extracting Crop-Specific Spectral Signatures

The ground truth mask can be applied to the hyperspectral cube to extract the spectral measurements of a particular crop.

```python
mask = gt == 7

celery_spectra = cube[mask]

print(celery_spectra.shape)
```

Resulting shape:

```text
(Number of celery pixels, 204)
```

Every row represents a celery pixel, and every column represents a spectral band.

### Calculating the Mean Spectral Signature

```python
mean_celery = np.nanmean(celery_spectra, axis=0)

print(mean_celery.shape)
```

Resulting shape:

```text
(204,)
```

Using `axis=0` calculates the average across all selected pixels independently for each spectral band.

### Visualizing the Mean Spectral Signature

```python
bands = np.arange(1, cube.shape[2] + 1)

plt.plot(bands, mean_celery)

plt.xlabel("Band Number")
plt.ylabel("Mean Spectral Measurement")
plt.title("Mean Spectral Signature of Celery")
plt.grid()

plt.show()
```

This technique provides a representative spectral profile for a particular labelled crop class.

---

## 16. Comparing ENVI and MAT Formats

| Feature | ENVI | MAT |
|---|---|---|
| File extension | .hdr + binary file | .mat |
| Primary Python library | Spectral Python | SciPy / h5py |
| Metadata | Structured header file | Optional stored variables |
| Wavelength information | Can be specified in header | May not be available |
| Interleave | BSQ, BIL, BIP | MATLAB array storage conventions |
| Data type | Specified in header | Stored with each variable |
| Multiple named variables | Not typically within the binary cube | Supported |
| Ground truth | Can be stored separately | Commonly provided as a separate MAT file |
| Common applications | Remote sensing and image processing | Scientific research and machine learning |

Once the hyperspectral cube is extracted as a NumPy array, many processing and visualization operations remain independent of the original file format.

---

## 17. Important Technical Considerations

- Always inspect dictionary keys before extracting variables.
- Verify the shape and data type of the hyperspectral cube.
- Confirm that the spatial dimensions of the ground truth and hyperspectral cube match.
- Do not assume spectral measurements are reflectance without supporting documentation.
- Do not assign arbitrary wavelengths to spectral bands.
- The removal of water-absorption bands does not necessarily indicate complete radiometric correction.
- Treat ground truth labels as categorical values rather than continuous numerical measurements.
- Exclude unlabelled pixels when performing supervised classification.
- Preserve original measurements when applying normalization or visualization transformations.
- MATLAB v7.3 files use HDF5 and generally require libraries such as h5py instead of SciPy's `loadmat()`.

---

## 18. Key Learnings

Through MAT format analysis, the following concepts were explored:

- MATLAB file structure.
- Loading MAT files using SciPy.
- Dictionary-based data extraction.
- Hyperspectral cube representation.
- Spatial and spectral dimensions.
- Statistical data analysis.
- Pixel spectrum extraction.
- Spectral visualization.
- Histogram analysis.
- Individual band visualization.
- Ground truth representation.
- Class distribution analysis.
- Boolean masking.
- Crop-specific spectral signature extraction.
- Differences between ENVI and MAT data formats.

---

## 19. Future Scope

The next stages of hyperspectral research include:

- GeoTIFF data format analysis.
- Comparison of spectral signatures across crop classes.
- RGB and false-colour composite generation.
- Spectral normalization and preprocessing.
- Noise reduction.
- Spectral similarity measurement.
- Spectral indices.
- Principal Component Analysis (PCA).
- Feature extraction and dimensionality reduction.
- Supervised hyperspectral image classification.
- Model performance evaluation.

---

## 20. Conclusion

The MAT file format provides a convenient way to store and distribute multidimensional hyperspectral datasets for scientific research.

The Salinas dataset demonstrates how hyperspectral measurements and ground truth labels can be combined to perform crop-specific spectral analysis and prepare data for supervised machine learning.

Although ENVI and MAT differ in their storage structures and metadata representation, the underlying hyperspectral processing techniques remain largely consistent once the data is converted into NumPy arrays.