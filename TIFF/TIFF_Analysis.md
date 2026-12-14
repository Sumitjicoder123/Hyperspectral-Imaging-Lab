# TIFF / GeoTIFF Data Analysis

## 1. Introduction

TIFF (Tagged Image File Format) is used to store raster images and metadata. GeoTIFF extends TIFF by supporting geospatial information, allowing pixels to be associated with real-world geographical locations.

The `.tif` and `.tiff` extensions represent the same file format.

## 2. Dataset Information

| Parameter | Value |
|---|---|
| Dataset | Elies RGB |
| Rows | 2496 |
| Columns | 3010 |
| Stored bands | 4 |
| Original shape | (4, 2496, 3010) |
| Transposed shape | (2496, 3010, 4) |
| Total pixels | 7,512,960 |

## 3. Loading and Array Transformation

```python
import rasterio
import numpy as np
import matplotlib.pyplot as plt

img = rasterio.open("elies_rgb.tif")

cube = img.read()
cube = cube.transpose(1, 2, 0)
```

Rasterio loads data in `(Bands, Rows, Columns)` format. The transpose operation converts it into `(Rows, Columns, Bands)` without changing pixel-band relationships.

## 4. Metadata Analysis

```python
print(img.meta)
print(img.colorinterp)
print(img.crs)
print(img.transform)
print(img.res)
print(img.bounds)
print(img.nodata)
print(img.tags())
print(img.descriptions)
```

| Parameter | Description |
|---|---|
| CRS | Coordinate Reference System |
| Transform | Converts pixel indices into spatial coordinates |
| Resolution | Spatial size of each pixel |
| Bounds | Geographical extent of the raster |
| NoData | Missing or invalid data value |
| Colorinterp | Interpretation of individual bands |
| Tags | Additional metadata |

## 5. RGB Visualization

```python
rgb = cube[:, :, :3]

plt.imshow(rgb)
plt.title("RGB Image")
plt.show()
```

This assumes the first three bands are RGB and have a suitable display range. The fourth band may represent transparency (alpha), which must be verified using colour interpretation.

## 6. Geospatial Concepts

### Coordinate Reference System (CRS)

Defines how spatial coordinates correspond to locations on Earth.

### Affine Transformation

Converts pixel coordinates into spatial coordinates using:

$$
X = a \times col + b \times row + c
$$

$$
Y = d \times col + e \times row + f
$$

### Spatial Resolution

Represents the spatial size of an individual pixel in CRS units.

### Bounds

Defines the geographical extent of the raster.

## 7. Geographical Location Extraction

```python
from rasterio.warp import transform

row = img.height // 2
col = img.width // 2

x, y = img.xy(row, col)

lon, lat = transform(
    img.crs,
    "EPSG:4326",
    [x],
    [y]
)

print("Latitude:", lat[0])
print("Longitude:", lon[0])
```

### Observed Coordinates

- **Latitude:** 40.74284739575109
- **Longitude:** 22.7724368476602
- **Region:** Near Thessaloniki, Greece

### Coordinate Transformation Pipeline

```mermaid
flowchart TD
    A[Pixel Coordinates] --> B[Affine Transformation]
    B --> C[Spatial Coordinates]
    C --> D[CRS Transformation]
    D --> E[Latitude and Longitude]
```

## 8. Key Learnings

- TIFF and GeoTIFF fundamentals
- Band-first and band-last representations
- NumPy transpose operation
- Metadata extraction
- RGB and alpha channel concepts
- Coordinate Reference Systems
- Affine transformation
- Spatial resolution and raster bounds
- Geographical coordinate extraction

## 9. Limitations

- The dataset does not provide sufficient bands for hyperspectral analysis.
- The fourth band's interpretation requires verification.
- RGB intensities cannot automatically be considered reflectance.
- NDVI requires appropriate red and near-infrared measurements.

## 10. Conclusion

GeoTIFF analysis establishes the relationship between raster pixels and real-world geographical locations. These concepts provide a foundation for geospatial hyperspectral processing, precision agriculture and satellite imagery analysis.
