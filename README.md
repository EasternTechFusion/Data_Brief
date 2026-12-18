# Data_Brief: hourly and daily vapor pressure deficit (VPD) from an IoT station, ERA5-Land and ERA5, with NDVI

Dataset accompanying the *Data in Brief* article **"Hourly and daily vapor pressure deficit from an IoT weather station and the ERA5 and ERA5-Land reanalyses for vegetation-index studies"** (Mueanchamnong and Thongnim, Department of Mathematics, Faculty of Science, Burapha University, Thailand).

It contains paired hourly and daily meteorological data for one commercial durian orchard (about 7.2 ha) in Makham district, Chanthaburi province, Thailand, from three sources, plus NDVI of the same orchard:

1. a ground-based **IoT meteorological station**,
2. **ERA5-Land** reanalysis (about 0.1° grid),
3. **ERA5** reanalysis (about 0.25° grid),
4. **NDVI** of the orchard from satellite images (table, RGB images and heatmaps).

**Period:** 13 December 2025 to 28 October 2026 (320 calendar days) for the station, ERA5-Land and ERA5. NDVI covers 13 December 2025 to 29 September 2026. All processed timestamps are local time (UTC+7).

> Neither the station nor the reanalyses should be treated as ground truth. ERA5-Land is driven by ERA5 atmospheric forcing, so the two reanalyses are **not independent**. See the article for the comparison and limitations.

## Folder structure

```
Data/
├── RawData/
│   ├── RawData_IOT.csv            station records as logged (before cleaning)
│   ├── RawData_ERA5Land.csv       ERA5-Land as retrieved (UTC, Kelvin, accumulations)
│   └── RawData_ERA5.csv           ERA5 as retrieved (UTC, Kelvin, accumulations)
├── ProcessedData/
│   ├── DataIOT_Hourly.csv         cleaned, hourly station data
│   ├── DataIOT_Daily.csv          cleaned, daily station data
│   ├── ERA5Land_Hourly.csv        converted ERA5-Land, hourly
│   ├── ERA5Land_Daily.csv         daily ERA5-Land summaries
│   ├── ERA5_Hourly.csv            converted ERA5, hourly
│   └── ERA5_Daily.csv             daily ERA5 summaries
└── NDVI/
    ├── NDVI_Daily_Value.csv       mean NDVI and cloud percentage per satellite acquisition
    ├── RGB_NDVI/                  RGB composite of each acquisition (YYYY-MM-DD.png)
    └── Heatmap_NDVI/              NDVI heatmap of each acquisition (YYYY-MM-DD_NDVI.png)
```

| File | Content | Resolution | Rows | Period (local time) |
|---|---|---|---|---|
| `RawData_IOT.csv` | Station records as logged | 20 min, 10 min, 5 s | 620,927 (non-blank) | 13 Dec 2025 17:50 – 28 Oct 2026 23:59 |
| `DataIOT_Hourly.csv` | Cleaned, aggregated station data | Hourly | 7,663 | 13 Dec 2025 17:00 – 28 Oct 2026 23:00 |
| `DataIOT_Daily.csv` | Cleaned, aggregated station data | Daily | 320 | 13 Dec 2025 – 28 Oct 2026 |
| `RawData_ERA5Land.csv` | ERA5-Land as retrieved | Hourly | 7,673 | 12 Dec 2025 17:00 – 28 Oct 2026 14:00 (UTC) |
| `ERA5Land_Hourly.csv` | Converted ERA5-Land, with RH and VPD | Hourly | 7,673 | 13 Dec 2025 00:00 – 28 Oct 2026 21:00 |
| `ERA5Land_Daily.csv` | Daily ERA5-Land summaries | Daily | 320 | 13 Dec 2025 – 28 Oct 2026 |
| `RawData_ERA5.csv` | ERA5 as retrieved | Hourly | 7,680 | 12 Dec 2025 17:00 – 28 Oct 2026 16:00 (UTC) |
| `ERA5_Hourly.csv` | Converted ERA5, with RH and VPD | Hourly | 7,680 | 13 Dec 2025 00:00 – 28 Oct 2026 23:00 |
| `ERA5_Daily.csv` | Daily ERA5 summaries | Daily | 320 | 13 Dec 2025 – 28 Oct 2026 |
| `NDVI_Daily_Value.csv` | Mean NDVI and cloud % per acquisition | 2–10 days (mostly 5) | 69 | 13 Dec 2025 – 29 Sep 2026 |
| `RGB_NDVI/`, `Heatmap_NDVI/` | PNG images, one per acquisition | per acquisition | 69 each | 13 Dec 2025 – 29 Sep 2026 |

Some CSV files end with delimiter-only lines (station hourly: 120, station daily: 5, raw station: 38,386 including those inside the file, ERA5-Land raw and hourly: 2). Skip blank rows when reading.

## Variable dictionary

Saturation vapor pressure (kPa, T in °C): `e_s(T) = 0.6108 · exp(17.27 T / (T + 237.3))`.
VPD = `e_s(T) − e_a`, with `e_a = e_s(T_d)` for the reanalyses (dew point) and `e_a = e_s(T)·RH/100` for the station.

### Station: `DataIOT_Hourly.csv` (`datetime`) and `DataIOT_Daily.csv` (`date`)

| Variable | Unit | Description |
|---|---|---|
| `datetime` / `date` | local time | Start of the hour / calendar day (format `m/d/Y H:M` and `m/d/Y`) |
| `Temp(C)` | °C | Mean air temperature of records with a valid temperature |
| `Humid(%RH)` | % | Mean relative humidity (maximum about 82 %) |
| `Rain(mm)` | mm | Sum of rain readings in the period. **Not valid** on 21, 27 and 28 Dec 2025 or from 11 Aug 2026 |
| `WindSpeed(m/s)` | m s⁻¹ | Mean wind speed (zero for the first 88.5 h) |
| `VPD(kpa)` | kPa | Mean of instantaneous device-reported VPD in the period |
| `Lux(klux)` | klux | Mean illuminance (maximum about 105 klux) |
| `n_obs` | count | Number of valid records in the period (use it to filter) |

Hourly values are means of the records in each hour (rain is summed). Daily values are means over all records of the local day, so each hour is weighted by its number of records.

### ERA5-Land: `ERA5Land_Hourly.csv`

| Variable | Unit | Description |
|---|---|---|
| `timestamp`, `date_local`, `timestamp_utc` | local, local date, UTC | Hour label in UTC+7, its date, and the same hour in UTC. Instantaneous variables are valid at the label; accumulated ones (radiation, precipitation, potential evaporation) refer to the preceding hour |
| `temperature_2m_c` | °C | 2 m air temperature |
| `dewpoint_temperature_2m_c` | °C | 2 m dew point |
| `relative_humidity` | % | `100·e_s(T_d)/e_s(T)` |
| `vpd_kpa` | kPa | `e_s(T) − e_s(T_d)` |
| `light_intensity_wm2` | W m⁻² | Downward surface solar radiation (hourly J m⁻² ÷ 3600; 133 slightly negative raw values set to 0) |
| `precip_mm` | mm | Hourly precipitation |
| `wind_speed_ms` | m s⁻¹ | 10 m wind speed from the u and v components |
| `volumetric_soil_water_layer_1` | m³ m⁻³ | Soil water, top layer (0–7 cm) |
| `pet_mm` | mm | Potential evaporation, sign reversed and values above 0 set to 0 |

### ERA5-Land: `ERA5Land_Daily.csv`

| Variable | Unit | Description |
|---|---|---|
| `date` | local date | Calendar day (format `m/d/Y`) |
| `tmean`, `tmax`, `tmin` | °C | Mean, maximum, minimum of hourly temperature |
| `rh_mean` | % | Mean hourly relative humidity |
| `vpd_mean`, `vpd_max` | kPa | Mean and maximum of hourly VPD |
| `wind_ms` | m s⁻¹ | Mean hourly 10 m wind speed |
| `soil_moisture_l1` | m³ m⁻³ | Daily mean top-layer soil water |
| `sw_mjm2` | MJ m⁻² d⁻¹ | Daily sum of downward solar radiation |
| `precip_mm`, `pet_mm` | mm d⁻¹ | Daily sums; day D covers the 01:00 to 00:00 (next day) labels |
| `par_mjm2` | MJ m⁻² d⁻¹ | Photosynthetically active radiation, 0.45 × `sw_mjm2` |

### ERA5: `ERA5_Hourly.csv` and `ERA5_Daily.csv`

Same definitions as ERA5-Land, with these differences: hourly files hold `timestamp` (format `YYYY-MM-DD HH:MM:SS`), `date_local`, `timestamp_utc`, `temperature_2m_c`, `dewpoint_temperature_2m_c`, `relative_humidity`, `vpd_kpa`, `light_intensity_wm2`, `precip_mm` and `volumetric_soil_water_layer_1`. The daily file holds `date` (`YYYY-MM-DD`), `tmean`, `tmax`, `tmin`, `rh_mean`, `vpd_mean`, `vpd_max`, `soil_moisture_l1`, `sw_mjm2`, `precip_mm` and `par_mjm2`. No wind, pressure or potential evaporation was retrieved. In 13 hours the dew point slightly exceeds the temperature; there `relative_humidity` is set to 100 % and `vpd_kpa` to 0.

### Raw reanalysis files

`RawData_ERA5Land.csv` and `RawData_ERA5.csv` keep the original units (K, J m⁻², m, Pa, m s⁻¹) with `time_utc` and `time_local`, and all four soil-water layers. `RawData_ERA5Land.csv` also holds the cell coordinates, the wind components, the surface pressure and the potential evaporation.

### NDVI: `NDVI_Daily_Value.csv`

| Variable | Description |
|---|---|
| `date` | Date and time of the acquisition, `d/m/Y, H:M:S` (about 03:44 in every row) |
| `ndvi_mean` | Mean NDVI of the orchard area (−0.05 to 0.71) |
| `cloud_pct` | Cloud percentage of the acquisition (0.15 to 100) |

Despite the file name this is **not a daily series**: acquisitions are 5 days apart in 45 of 68 intervals, 2 or 3 days apart in 22, and 10 days apart once. Only 14 of the 69 acquisitions have cloud ≤ 20 %, all between 30 Dec 2025 and 12 Apr 2026. Images are named by acquisition date; RGB images are 209 × 250 px, heatmaps 623 × 627 px with a fixed colour scale of 0 to 1.

## Data quality and known issues

- Station logging changed from about 20 min to about 10 min (from 2 Mar 2026) and to a nominal 5 s (from 11 Aug 2026). Filter with `n_obs`.
- Station hourly file: 104 hours have no valid temperature; 13 hours have `n_obs = 0` but a non-missing VPD (16 Dec 2025 23:00 – 17 Dec 2025 09:00 and 10 Sep 2026 07:00–08:00), which should be excluded; 5 hours have a mean temperature below 10 °C.
- Station rain is not valid on 21, 27 and 28 Dec 2025 or from 11 Aug 2026; use ERA5-Land precipitation then.
- Station RH (about 82 % maximum) and illuminance (about 105 klux maximum) appear limited by the sensors, which would bias station VPD at humid times.
- 13 Dec 2025 (station) and 28 Oct 2026 (ERA5-Land, 17 of 24 hours) are partial days. The daily files have no completeness flag.
- Date formats differ between files (`m/d/Y` for the station and ERA5-Land, `YYYY-MM-DD` for ERA5, `d/m/Y` with time for NDVI); parse each file with its own format.
- NDVI ends on 29 Sep 2026, 29 days before the end of the VPD record.
- One site and under one year of data: seasonal and inter-annual behavior cannot be assessed.

Full details, quality-control steps and a technical validation (agreement between the three VPD series) are in the article.

## Reading the data

```python
import pandas as pd

iot = pd.read_csv("ProcessedData/DataIOT_Hourly.csv", encoding="utf-8-sig").dropna(how="all")
iot["datetime"] = pd.to_datetime(iot["datetime"], format="%m/%d/%Y %H:%M")

era5l = pd.read_csv("ProcessedData/ERA5Land_Hourly.csv", encoding="utf-8-sig").dropna(how="all")
era5l["timestamp"] = pd.to_datetime(era5l["timestamp"], format="%m/%d/%Y %H:%M")

era5 = pd.read_csv("ProcessedData/ERA5_Hourly.csv", encoding="utf-8-sig")
era5["timestamp"] = pd.to_datetime(era5["timestamp"])

ndvi = pd.read_csv("NDVI/NDVI_Daily_Value.csv", encoding="utf-8-sig")
ndvi["date"] = pd.to_datetime(ndvi["date"], format="%d/%m/%Y, %H:%M:%S")
```

## Sources

- ERA5-Land: Muñoz-Sabater et al. (2021), *Earth Syst. Sci. Data* 13, 4349–4383. Retrieved through Google Earth Engine for one grid cell.
- ERA5: Hersbach et al. (2020), *Q. J. R. Meteorol. Soc.* 146, 1999–2049. Retrieved through Google Earth Engine for one grid cell.
- Station: IoT meteorological station in the orchard (sensor models: TODO).
- NDVI: satellite product, resolution and cloud masking: TODO.

## Licence, citation and contact

- Licence: **TODO** (for example CC BY 4.0).
- DOI of the deposited dataset: **TODO**.
- Citation: **TODO** (article reference once published).
- Corresponding author: Pattharaporn Thongnim, pattharaporn@buu.ac.th. First author: Sueppong Mueanchamnong, sueppong.mu@buu.ac.th.
