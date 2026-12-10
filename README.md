# MERRA2-CNN-HAQAST PM2.5 QFLAG Inspector

A step-by-step workflow to stream NASA GES DISC `MERRA2_CNN_HAQAST_PM25` (v1) NetCDF-4 granules via `earthaccess`, inspect `QFLAG` (Quality Flag) values across Nepal and Kathmandu, and filter surface $\text{PM}_{2.5}$ concentrations by quality level (`QFLAG >= 3`).

## Why This Exists
NASA Giovanni only exposes the `MERRA2_CNN_Surface_PM25` (*all quality levels*) variable for `MERRA2_CNN_HAQAST_PM25 v1` and omits the bundled `QFLAG` variable. Accessing the source NetCDF-4 granules from NASA GES DISC (DOI: `10.5067/OCKK5HCFW5N3`) allows you to inspect and filter by `QFLAG` directly.

### QFLAG Scale (`1` to `4`)
* **`4` (Highest Quality):** Grid cells within 100 km of ground-based reference monitors used in training/validation.
* **`3` (High Quality):** Recommended threshold (`QFLAG >= 3`) for quantitative air quality analysis.
* **`2` (Moderate Quality):** Lower confidence due to distance from reference stations.
* **`1` (Lowest Quality):** Remote/unmonitored regions with highest model uncertainty.

## Setup & Usage
1. Create a free NASA Earthdata account at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov/).
2. Install required packages:
   ```bash
   pip install earthaccess xarray h5netcdf netCDF4 numpy pandas matplotlib
