# White Nile Flood & Conflict Geospatial Pipeline

Reproducible Python and Google Earth Engine (GEE) notebooks analyzing the hydrological and security consequences of the 2019–2020 Indian Ocean Dipole (IOD) anomaly in South Sudan's Sudd wetland.

Developed as part of climate-security research at the Climate Policy Institute (Budapest, 2026). Full research context: [eandras12.github.io/research.html](https://eandras12.github.io/research.html).

## Repository Layout

```text
white-nile-climate-conflict-gis/
├── notebooks/
│   ├── 01_iod_dmi_timeseries.ipynb             # NOAA PSL DMI anomaly (2010–present)
│   ├── 02_chirps_precipitation_anomaly.ipynb   # GEE CHIRPS 2019–2020 vs. 10-year baseline
│   ├── 03_sudd_sentinel2_ndwi_expansion.ipynb  # GEE Sentinel-2 NDWI wetland expansion
│   └── 04_sudd_ndwi_acled_conflict_overlay.ipynb # Sentinel-2 NDWI + ACLED conflict heatmap
├── data/                                       # Place local CSV inputs here (see data/README.md)
├── figures/                                    # Exported plots and map snapshots
├── requirements.txt
└── LICENSE
```

## Setup & Data Access

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Set your Google Earth Engine Cloud Project ID:
   ```bash
   export GEE_PROJECT_ID="your-gcp-project-id"
   ```
3. **External datasets (not redistributed here):**
   See [`data/README.md`](data/README.md) for instructions on downloading `dmi.had.long.csv` (NOAA PSL) and `south_sudan_acled.csv` (ACLED). Raw ACLED CSV files are intentionally excluded per ACLED Terms of Use.

## License

MIT License — see [LICENSE](LICENSE).
