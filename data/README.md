# Data Directory (Not Redistributed)

Raw third-party datasets are intentionally excluded from Git (`.gitignore`) to comply with licensing terms (especially ACLED Terms of Use).

Place your downloaded files here before running the notebooks locally:

1. **`dmi.had.long.csv`** — NOAA PSL Dipole Mode Index (HadISST1.1) monthly time series.
   - Source: [NOAA PSL DMI](https://psl.noaa.gov/gcos_wgsp/Timeseries/DMI/)
   - Used by: `notebooks/01_iod_dmi_timeseries.ipynb`
2. **`south_sudan_acled.csv`** — ACLED geolocated conflict events for South Sudan.
   - Source: [ACLED Data Export Tool](https://acleddata.com/) (free academic/research registration required).
   - Used by: `notebooks/04_sudd_ndwi_acled_conflict_overlay.ipynb`

*(In Google Colab, you may either upload the CSV directly to `/content/` or mount this repository; the notebooks automatically check `../data/<filename>` first and fall back to `./<filename>`.)*
