# White Nile Flood & Conflict Geospatial Pipeline

Reproducible Python and Google Earth Engine (GEE) notebooks analyzing the hydrological and security consequences of the 2019–2020 Indian Ocean Dipole (IOD) anomaly in South Sudan's Sudd wetland.

Developed as part of climate-security research at the Climate Policy Institute (Budapest, 2026). Full research context: [eandras12.github.io/research.html](https://eandras12.github.io/research.html).

## Notebooks

| Notebook | Data Source | Purpose |
|---|---|---|
| [`notebooks/01_iod_dmi_timeseries.ipynb`](notebooks/01_iod_dmi_timeseries.ipynb) | NOAA PSL Dipole Mode Index (`dmi.had.long.csv`) | Plots the 2010–present IOD anomaly time series highlighting the 2019–2020 extreme positive phase. |
| [`notebooks/02_chirps_precipitation_anomaly.ipynb`](notebooks/02_chirps_precipitation_anomaly.ipynb) | Google Earth Engine (`UCSB-CHG/CHIRPS/DAILY`) | Compares cumulative 2019–2020 wet-season precipitation against the 10-year baseline across South Sudan and the White Nile catchment. |
| [`notebooks/03_sudd_sentinel2_ndwi_expansion.ipynb`](notebooks/03_sudd_sentinel2_ndwi_expansion.ipynb) | Google Earth Engine (`COPERNICUS/S2_SR_HARMONIZED`) | Computes Sentinel-2 NDWI water masks to map permanent wetland expansion along the Sudd perimeter. |
| [`notebooks/04_sudd_ndwi_acled_conflict_overlay.ipynb`](notebooks/04_sudd_ndwi_acled_conflict_overlay.ipynb) | Sentinel-2 NDWI + ACLED conflict events | Overlays geolocated conflict heatmaps (`folium.plugins.HeatMap`) onto flooded Sudd wetland boundaries. |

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
   - **NOAA PSL DMI:** Download `dmi.had.long.csv` from [NOAA PSL](https://psl.noaa.gov/gcos_wgsp/Timeseries/DMI/).
   - **ACLED Conflict Data:** Per ACLED's Terms of Use, raw event CSV files are not redistributed in this repository. Register for an academic/research export at [acleddata.com](https://acleddata.com/) and place the South Sudan export at `south_sudan_acled.csv` before running Notebook 04.

## License

MIT License — see [LICENSE](LICENSE).
