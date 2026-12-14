# Hyperspectral Data Analysis Using ENVI Format

## 1. Introduction

ENVI (Environment for Visualizing Images) is a widely used data format in hyperspectral imaging, remote sensing, satellite image processing and precision agriculture.

Unlike conventional RGB images, hyperspectral images contain numerous spectral bands that capture information across different wavelengths of the electromagnetic spectrum.

The ENVI format generally consists of two associated files:

| File | Purpose |
|---|---|
| `.hdr` | Stores metadata describing the hyperspectral image |
| `.img`, `.raw`, `.dat` or another binary extension | Stores the actual spectral measurements |

The header file provides the information required to correctly interpret the binary data.

---

## 2. Dataset Description

The dataset used in this analysis is an airborne hyperspectral reflectance image containing rice paddies and a road.

### Dataset Specifications

| Parameter | Value |
|---|---|
| Spatial rows | 96 |
| Spatial columns | 128 |
| Spectral bands | 300 |
| Total spatial pixels | 12,288 |
| Total spectral measurements | 3,686,400 |
| Starting wavelength | 392.10 nm |
| Ending wavelength | 1007.39 nm |
| Data type | Float32 |
| Data units | Reflectance |
| Interleave | BIL |
| Byte order | Little-endian |
| Reflectance scale factor | 1 |
| Ground truth | Not provided with the analyzed data |

The hyperspectral cube has the logical shape:

```text
(96, 128, 300)
```

Each spatial pixel contains 300 spectral measurements corresponding to different wavelengths.

---

## 3. Understanding the ENVI Header File

The header file contains metadata required to interpret the hyperspectral binary file.

An excerpt from the dataset header is shown below:

```text
ENVI
description = {FS60-CL airborne stitched reflectance
excerpt of rice paddies and a road.}

samples = 128
lines = 96
bands = 300
header offset = 0
file type = ENVI Standard
data type = 4
interleave = bil
byte order = 0
data ignore value = nan
data units = Reflectance
reflectance scale factor = 1
default bands = {119, 76, 33}
wavelength units = Nanometers
```

The header also contains a list of 300 wavelengths.

### Header Parameter Explanation

| Parameter | Description |
|---|---|
| `samples` | Number of spatial columns |
| `lines` | Number of spatial rows |
| `bands` | Number of spectral bands |
| `header offset` | Number of bytes to skip before reading binary measurements |
| `file type` | Type of ENVI data file |
| `data type` | Numerical representation of stored measurements |
| `interleave` | Arrangement of measurements inside the binary file |
| `byte order` | Ordering of bytes in multibyte numerical values |
| `data ignore value` | Value representing missing or invalid data |
| `data units` | Physical or numerical meaning of measurements |
| `reflectance scale factor` | Scaling factor associated with stored reflectance values |
| `default bands` | Recommended bands for RGB visualization |
| `wavelength units` | Unit used to represent wavelengths |
| `wavelength` | List of wavelengths associated with spectral bands |

---

## 4. Understanding ENVI Data Types

The ENVI header represents numerical data types using integer codes.

| ENVI Data Type | Numerical Representation | Size |
|---:|---|---:|
| 1 | Unsigned 8-bit integer | 1 byte |
| 2 | Signed 16-bit integer | 2 bytes |
| 3 | Signed 32-bit integer | 4 bytes |
| 4 | 32-bit floating point | 4 bytes |
| 5 | 64-bit floating point | 8 bytes |
| 12 | Unsigned 16-bit integer | 2 bytes |
| 13 | Unsigned 32-bit integer | 4 bytes |
| 14 | Signed 64-bit integer | 8 bytes |
| 15 | Unsigned 64-bit integer | 8 bytes |

The current dataset uses:

```text
data type = 4
```

Therefore, each spectral measurement is stored as a 32-bit floating-point number.

### Calculating Expected Binary File Size

```python
rows = 96
columns = 128
bands = 300
bytes_per_value = 4

file_size = rows * columns * bands * bytes_per_value

print(file_size)
print(file_size / (1024 ** 2))
```

Expected output:

```text
14745600 bytes
14.0625 MiB
```

This calculation assumes an uncompressed binary file with no additional padding and a header offset of zero.

---

## 5. Understanding Interleaving

Interleaving describes how hyperspectral measurements are arranged inside a binary file.

There are three common interleave formats:

- BSQ — Band Sequential
- BIL — Band Interleaved by Line
- BIP — Band Interleaved by Pixel

All three formats can store the same hyperspectral measurements. The difference is their storage arrangement.

### Example Hyperspectral Image

Consider an image containing two rows, two columns and three spectral bands.

```text
Band 1          Band 2          Band 3

1  2            5  6            9   10
3  4            7  8            11  12
```

### 5.1 BSQ — Band Sequential

In BSQ, all spatial measurements of one spectral band are stored together before moving to the next band.

```text
Band 1 → Band 2 → Band 3
```

Binary storage arrangement:

```text
1, 2, 3, 4,
5, 6, 7, 8,
9, 10, 11, 12
```

Logical storage shape:

```text
(Bands, Rows, Columns)
```

For the current dataset:

```text
(300, 96, 128)
```

BSQ is convenient for accessing complete spectral-band images.

### 5.2 BIL — Band Interleaved by Line

In BIL, all spectral bands associated with one spatial row are stored before moving to the next row.

```text
Row 1 → All bands
Row 2 → All bands
```

Binary storage arrangement:

```text
1, 2, 5, 6, 9, 10,
3, 4, 7, 8, 11, 12
```

Logical storage shape:

```text
(Rows, Bands, Columns)
```

For the current dataset:

```text
(96, 300, 128)
```

The rice paddy dataset uses BIL interleaving.

### 5.3 BIP — Band Interleaved by Pixel

In BIP, all spectral measurements belonging to one spatial pixel are stored together.

```text
Pixel (0,0) → All bands
Pixel (0,1) → All bands
Pixel (1,0) → All bands
Pixel (1,1) → All bands
```

Binary storage arrangement:

```text
1, 5, 9,
2, 6, 10,
3, 7, 11,
4, 8, 12
```

Logical storage shape:

```text
(Rows, Columns, Bands)
```

For the current dataset:

```text
(96, 128, 300)
```

BIP is convenient for extracting individual pixel spectra.

### Interleave Comparison

| Feature | BSQ | BIL | BIP |
|---|---|---|---|
| Full form | Band Sequential | Band Interleaved by Line | Band Interleaved by Pixel |
| Storage grouping | Spectral band | Spatial row | Spatial pixel |
| Logical arrangement | Bands, Rows, Columns | Rows, Bands, Columns | Rows, Columns, Bands |
| Convenient access | Complete bands | Spatial lines | Pixel spectra |

Interleaving changes the storage arrangement, not the underlying spectral information.

---

## 6. Understanding Byte Order

Byte order determines how the individual bytes of a multibyte numerical value are stored.

There are two common byte orders:

| ENVI Byte Order | Meaning |
|---:|---|
| 0 | Little-endian |
| 1 | Big-endian |

For example, consider a hexadecimal value:

```text
0x12345678
```

Its byte representation is:

```text
Little-endian: 78 56 34 12
Big-endian:    12 34 56 78
```

The current dataset specifies:

```text
byte order = 0
```

Therefore, its binary measurements use little-endian byte ordering.

Incorrect interpretation of byte order can produce incorrect numerical measurements.

---

## 7. Required Python Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from spectral.io import envi
```

### Installing Spectral Python

```bash
pip install spectral
```

For Jupyter Notebook:

```python
%pip install spectral
```

### Purpose of Each Library

| Library | Purpose |
|---|---|
| NumPy | Numerical and multidimensional array processing |
| Pandas | Tabular analysis of spectral measurements |
| Matplotlib | Image and spectral visualization |
| Seaborn | Statistical visualization |
| Spectral Python | Reading and processing hyperspectral images |

Spectral Python, commonly known as SPy, supports hyperspectral image formats such as ENVI.

---

## 8. Loading the ENVI Dataset

The `envi.open()` function reads the ENVI header and associates it with the corresponding binary file.

```python
img = envi.open("dataset.hdr", "dataset.img")
```

The filenames must be replaced with the actual dataset filenames.

### Inspecting the Image

```python
print(type(img))
print(img.shape)
print(img.metadata)
```

Spectral Python uses the header information to interpret the data type, interleave, dimensions and byte order of the binary file.

### Converting to a NumPy Array

```python
cube = np.asarray(img.load())

print(type(cube))
print(cube.shape)
print(cube.dtype)
```

Expected shape:

```text
(96, 128, 300)
```

Although the original binary file uses BIL interleaving, Spectral Python provides the loaded cube using the logical arrangement:

```text
(Rows, Columns, Bands)
```

This makes spatial and spectral indexing easier.

---

## 9. Reading ENVI Binary Data Manually

ENVI binary files can also be read using NumPy without Spectral Python, provided the required metadata is known.

```python
raw = np.fromfile("dataset.img", dtype="<f4")

print(raw.shape)
```

Here:

- `<` represents little-endian byte ordering.
- `f4` represents a four-byte floating-point value.

Expected number of measurements:

```text
3686400
```

Since the dataset uses BIL interleaving:

```python
bil = raw.reshape(96, 300, 128)

print(bil.shape)
```

Convert the arrangement into rows, columns and bands:

```python
cube_manual = bil.transpose(0, 2, 1)

print(cube_manual.shape)
```

Expected output:

```text
(96, 128, 300)
```

The transpose operation changes the axis arrangement:

```text
(Rows, Bands, Columns)

          ↓

(Rows, Columns, Bands)
```

The spectral measurements themselves remain unchanged.

This manual implementation is specific to the current dataset's data type, dimensions, byte order, interleave and zero header offset.

---

## 10. Understanding the Hyperspectral Cube

The loaded hyperspectral cube contains three dimensions:

```text
Axis 0 → Spatial rows
Axis 1 → Spatial columns
Axis 2 → Spectral bands
```

### Basic Information

```python
print("Shape:", cube.shape)
print("Dimensions:", cube.ndim)
print("Data Type:", cube.dtype)
print("Total Elements:", cube.size)
print("Memory Usage:", cube.nbytes)
```

### Accessing Hyperspectral Measurements

```python
# All spectral measurements of pixel (20,30)
cube[20, 30, :]

# All spatial measurements of band index 50
cube[:, :, 50]

# Measurement of pixel (20,30) at band index 50
cube[20, 30, 50]

# Extracting a spatial region
cube[10:30, 20:50, :]

# Extracting the first 50 spectral bands
cube[:, :, :50]
```

Each pixel contains a spectral profile rather than only three RGB measurements.

---

## 11. Understanding Reflectance

Reflectance represents the proportion of incident electromagnetic radiation reflected by a material.

A simplified expression is:

```text
Reflectance = Reflected radiation / Incident radiation
```

For example, a reflectance value of `0.25` corresponds to a reflectance of 25%.

The ENVI header specifies:

```text
data units = Reflectance
reflectance scale factor = 1
```

Therefore, the dataset is already provided in reflectance units without an additional scaling factor.

### Example from the Dataset

The first spectral measurement of pixel `(0,0)` is approximately:

```text
0.05263821
```

Its corresponding wavelength is:

```text
392.10 nm
```

This represents approximately 5.26% reflectance at that wavelength.

### Displaying Reflectance as a Percentage

```python
value = cube[0, 0, 0]

print(f"Reflectance: {value:.6f}")
print(f"Reflectance Percentage: {value:.2%}")
```

---

## 12. Dark and White Reference Correction

Raw hyperspectral measurements can be affected by sensor noise, dark current, illumination conditions and wavelength-dependent sensor response.

Dark and white reference correction is commonly used to estimate reflectance from raw measurements.

### Dark Reference

A dark reference is captured when incident light is blocked from reaching the sensor.

It helps estimate sensor offsets, dark current and other background contributions.

The sensor remains operational during the dark reference measurement.

### White Reference

A white reference is captured using a reference material with known reflectance properties under appropriate illumination conditions.

It helps account for illumination intensity and wavelength-dependent sensor response.

### Reflectance Correction Formula

```text
R = (I - D) / (W - D) × R_reference
```

Where:

| Symbol | Meaning |
|---|---|
| R | Estimated sample reflectance |
| I | Raw sample measurement |
| D | Dark reference measurement |
| W | White reference measurement |
| R_reference | Known reflectance of the reference material |

For an ideal white reference with reflectance equal to 1:

```text
R = (I - D) / (W - D)
```

### Numerical Example

```python
sample = 1250
dark = 50
white = 2050

reflectance = (sample - dark) / (white - dark)

print