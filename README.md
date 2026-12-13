# FS60-CL airborne hyperspectral sample

Measured visible and near-infrared data of rice paddies and a road. This excerpt
comes from the equipment supplier's stitched airborne reflectance mosaic.
Precisometer prepared the downloadable subset and RGB preview.

## Open the sample

Keep `fs60-cl-rice-paddies.hdr` and `fs60-cl-rice-paddies.img` in the same folder.
Open the header in an ENVI-compatible application. If your reader asks for a data
file, select the paired `.img`.

- Size: 128 columns × 96 rows × 300 spectral bands.
- Wavelength centres: 392.10–1007.39 nm. Every source band is retained and its centre is listed in the header.
- Storage: ENVI standard, little-endian 32-bit floating point, band-interleaved by line (BIL), byte offset 0.
- Reflectance scale factor: 1. About 1.6% of values in this excerpt exceed 1
  in the supplied mosaic. They are preserved without clipping. NaN marks
  missing data if present.
- Excerpt: source mosaic columns 483–994 and rows 342–725
  (one-based selection bounds). The download retains every fourth column and
  row, starting at column 483 and row 342. Selected reflectance values are unchanged.
- RGB preview: measured bands at 639.71 nm (red), 549.67 nm (green) and 459.33 nm (blue).
  A shared 2nd–98th percentile stretch, gamma 2.2 and 4× bicubic display scaling were applied to the preview only.

## Acquisition and processing

- Model: FS60-CL. The original acquisition header records spatial and spectral
  binning factors of 4 and dark-current subtraction enabled.
- The acquisition header records exposure value 17269 and gain value 0.
  It does not specify their units.
- The supplied acquisition includes white and dark reference files. The
  stitched source is labelled reflectance and lists line radiometry v1.
  The supplied files do not describe the reference material or radiometric
  procedure in enough detail to reproduce the calibration.
- No spectral resampling, recalibration or additional map processing was
  applied to the excerpt. The sample omits georeferencing, flight logs, and
  separate reference files.
