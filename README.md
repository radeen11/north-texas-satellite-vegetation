# North Texas Satellite Vegetation Change Analysis (2016–2025)

An exploratory, reproducible Google Earth Engine / Python analysis of summer vegetation greenness across a **rectangular North Texas study area** containing Plano and Richardson and surrounding areas. It compares **Landsat 8 Collection 2 Tier 1 Level-2 surface reflectance** observations from June–August 2016 and June–August 2025.

**Important:** This is **NDVI change detection**, not a validated land-cover classification, deforestation estimate, or proof of urban-development impacts.

## Results

| Measure | Value |
| --- | ---: |
| 2016 mean NDVI (paired valid pixels) | 0.439365 |
| 2025 mean NDVI (paired valid pixels) | 0.433015 |
| Mean change, 2025 − 2016 | −0.006350 |
| Rectangle area | 59,615.08 ha |
| Valid paired area | 59,588.35 ha (99.96%) |
| NDVI decrease < −0.10 | 4,892.01 ha (8.21%) |
| NDVI increase > +0.10 | 3,206.38 ha (5.38%) |
| Change within ±0.10 | 51,489.96 ha (86.41%) |

The categories partition the **valid paired area**. The 0.10 threshold is **exploratory**, not a calibrated ecological or regulatory threshold. The slight negative overall mean should not be treated as evidence of permanent vegetation loss without further validation.

## Figures

![Summer 2016 and 2025 NDVI comparisons](figures/ndvi_2016_vs_2025.png)

![NDVI difference](figures/ndvi_change_map.png)

![NDVI change categories](figures/ndvi_change_summary.png)

## Reproduce

1. Register a Google Cloud project for [Google Earth Engine access](https://developers.google.com/earth-engine/guides/access).
2. In Colab, use **File → Open notebook → GitHub**, paste this repository URL, and select [the notebook](notebooks/North_Texas_Vegetation_Change.ipynb). For local Jupyter, install the listed packages with `python -m pip install -r requirements.txt` and open the same notebook.
3. Run the cells in order. Enter your Cloud project ID when prompted (or set `EE_PROJECT` before launching Jupyter), and complete the Earth Engine sign-in. Internet access is required.
4. Find the three rerun PNGs in `output/figures/` and the CSV in `output/results/`, relative to the notebook's working directory.

The table above reports the original run. See [Methods and quality notes](METHODS.md) for the checks performed and limitations.

The notebook uses `LANDSAT/LC08/C02/T1_L2` with the study rectangle:
**longitude −96.85 to −96.60, latitude 32.90 to 33.13 (WGS84)**.
It filters the two summers to June 1 through August 31, applies a QA_PIXEL bitmask (bits 0–5), uses the Collection 2 Level-2 reflectance scale factor `0.0000275` and offset `−0.2` on red (`SR_B4`) and near-infrared (`SR_B5`), computes `(NIR − Red)/(NIR + Red)`, takes the per-pixel summer median, and calculates 2025 minus 2016 NDVI where both composites are valid.

The area results come from pixel-area integration at a nominal 30 m scale. Reruns may differ due to dataset updates, projection/scale choices, and processing settings. See [`METHODS.md`](METHODS.md).

## Files

- `notebooks/North_Texas_Vegetation_Change.ipynb` — analysis code, with cleared outputs
- `figures/` — three PNG charts and maps produced by the original notebook
- `results/ndvi_change_results.csv` — measured area breakdown
- `METHODS.md` — data provenance, QA details, limitations and suggested next validation steps
- `requirements.txt` — Python dependencies

## Interpretation and limitations

The *difference of two summer median NDVI composites* is descriptive. Land management, precipitation, temperature, crop cycles, seasonal observation dates, atmospheric effects, sensor uncertainties, and mixed pixels may influence differences. The 99.96% spatial coverage check **does not** establish equal numbers or distributions of clear observations in both periods, and no field observations or independent validation were performed. No city-border clipping was used. Satellite RGB images are not used to classify land-cover type. The color display clips changes to ±0.30 for legibility.

Data: [Google Earth Engine Landsat 8 Collection 2 Level-2 catalog](https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2). This is an independent educational portfolio exercise, not an official USGS or Google assessment.
