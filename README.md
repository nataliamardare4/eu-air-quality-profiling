# EU Air Quality Profiling

`python` `pandas` `rasterio` `geopandas` `jupyter` `data-quality`

Profiling and validation of three air quality grids for Europe in 2024: NO₂, PM2.5 and O₃. The notebook first checks that the data can be trusted, then summarises it and draws it on a map.

![NO₂ in Europe, 2024](./figures/no2_map_2024.png)

**Notebook:** [`01_air_quality_profiling.ipynb`](./01_air_quality_profiling.ipynb) (GitHub shows it with saved results, no setup needed)

## What the notebook checks

| Check | Result |
| :--- | :--- |
| Input files present | Yes |
| Cell size | 1 km in all three grids |
| Valid cells | 5,903,167 in each grid |
| Negative concentrations | 0 |
| Boundaries and grids overlap (EPSG:3035) | Yes |

Empty cells, such as the sea, are masked before any calculation.

## Results

| Pollutant | Period | Mean | Std | Min | Max |
| :--- | :--- | ---: | ---: | ---: | ---: |
| NO₂ | Annual average | 4.16 | 3.11 | 0.05 | 49.32 |
| PM2.5 | Annual average | 7.07 | 3.66 | 0.93 | 57.66 |
| O₃ | Peak season | 91.01 | 10.60 | 63.37 | 132.85 |

Values in µg/m³, also saved in [`air_quality_statistics_2024.csv`](./air_quality_statistics_2024.csv). The other maps: [PM2.5](./figures/pm25_map_2024.png) and [O₃](./figures/o3_map_2024.png).

## Limits

- The means are averages over grid cells, not over people. They do not measure population exposure.
- O₃ covers the peak season, while NO₂ and PM2.5 are annual averages, so their levels should not be compared.
- The grids are interpolated estimates, not direct measurements at every point. EEA describes the O₃ file as interim data.
- The notebook covers one year, so it says nothing about trends.

## Run it

1. Clone the repository and install the libraries (tested with Python 3.12):

   ```bash
   git clone https://github.com/nataliamardare4/eu-air-quality-profiling.git
   cd eu-air-quality-profiling
   pip install -r requirements.txt
   ```

2. Download the three grids from the European Environment Agency and save them in `data/` with these names. They are about 80 MB each, so they are not stored here.

   | File name | Source |
   | :--- | :--- |
   | `air_quality_NO2_2024.tif` | [NO₂ 2024](https://sdi.eea.europa.eu/datastore/public?path=/eea_r_3035_1_km_aq-interpolated-no2_p_2024_v00_r00) |
   | `air_quality_PM25_avg24_int.tif` | [PM2.5 2024, annual average](https://www.eea.europa.eu/en/datahub/datahubitem-view/938bea70-07fc-47e9-8559-8a09f7f92494) |
   | `air_quality_o3_peak24_int.tif` | [O₃ 2024, peak season](https://www.eea.europa.eu/en/datahub/datahubitem-view/c816f363-a892-4f62-86d1-0460437bc023) |

3. Open the notebook from the repository folder and choose **Run All**.

## Sources

- Air quality grids: European Environment Agency (EEA), interpolated data 2024
- Country boundaries: [Natural Earth](https://www.naturalearthdata.com/), Admin 0 Countries, reprojected to EPSG:3035

## In breve (IT)

Profilazione e validazione di tre griglie europee sulla qualità dell'aria nel 2024 (NO₂, PM2.5, O₃): controllo dei file, della risoluzione, delle celle valide e dei valori negativi, poi statistiche e mappe con i confini dei paesi.

---

*Part of the full portfolio: [Data Analytics Portfolio](https://github.com/nataliamardare4/data-analytics-portfolio)*
