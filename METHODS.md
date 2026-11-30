# Methods and quality notes

## Data provenance
The notebook queries the Google Earth Engine collection `LANDSAT/LC08/C02/T1_L2`. Source: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2

Two seasonal filters: `[2016-06-01, 2016-09-01)` and `[2025-06-01, 2025-09-01)`. The original notebook reported 11 intersecting scenes in each seasonal collection. These are **scenes**, not the number of valid observations for each pixel.

## Study geometry
A rectangular WGS84 region defined by `[−96.85, 32.90, −96.60, 33.13]`; surrounding territory is included. The project **does not** clip to Plano or Richardson city limits.

## Algorithm
1. Remove pixels flagged as fill, dilated cloud, cirrus, cloud, cloud shadow, or snow based on `QA_PIXEL` bits 0–5.
2. Scale red and NIR surface reflectance bands using factor `0.0000275` and offset `−0.2`.
3. Compute NDVI `(NIR−Red)/(NIR+Red)` for each image, then take median NDVI for each summer.
4. Compute differences only where both median composites are valid.
5. Define exploratory categories using 2025−2016 NDVI: decrease < −0.10; increase > +0.10; remaining within ±0.10.
6. Sum pixel areas at `scale=30`, in hectares. Summary CSV proportions are each category divided by their sum. Compute paired mean NDVI over the same mask.

## Numeric cross-check
The included CSV sums to 59,588.35 ha and percentages sum to 100%. The notebook printed 59,615.08 ha of total rectangle area and 99.96% valid paired coverage. This package verifies consistency of saved output files, **not** an independent rerun of Earth Engine processing.

## Known limitations
- High overall clear-pixel coverage is not an observation-count, cloud-mask-quality, or sampling-distribution assessment.
- The comparison of **median NDVI** is not equivalent to a classification of vegetation-covered hectares.
- Threshold ±0.10 was selected for exploration; sensitivity to thresholds should be tested.
- QA_PIXEL bit masking is a basic cloud filter; extra saturation (`QA_RADSAT`), aerosol, and water-specific checks could improve reliability.
- 30 m pixels contain mixed surfaces and can obscure small changes.
- The NDVI ratio uses the scaled red and near-infrared bands directly. The original workflow does not apply a separate reflectance plausibility mask or test sensitivity to near-zero denominators.
- Landsat scene dates, collection revision, valid-pixel counts, and per-pixel sample distributions were not retained in a machine-readable manifest in the supplied notebook.
- No weather normalization, field verification, ground-truth accuracy assessment, statistical significance testing, or causal inference was conducted.

## Improvements
Export scene metadata, per-pixel valid-observation counts, and paired temporal-distribution summaries; assess cloud QA and input reflectance plausibility; repeat using multiple years per endpoint, or compare with independently validated land-cover labels and weather records.
