# Hourly and daily vapor pressure deficit from an IoT weather station and ERA5-Land reanalysis, with NDVI of the same orchard

Dataset repository for the Data in Brief article *"Hourly and daily vapor pressure deficit from an IoT weather station and ERA5-Land reanalysis for vegetation-index studies"* (Mueanchamnong and Thongnim, Department of Mathematics, Faculty of Science, Burapha University, Thailand).

## 1. What this dataset contains

Paired atmospheric data for one commercial durian orchard (Makham district, Chanthaburi province, Thailand), from two sources, plus a satellite NDVI series of the same orchard:

| Source | What it is | Period |
|---|---|---|
| IoT weather station | Ground measurements of air temperature, relative humidity, rain, wind speed and illuminance, with device-reported VPD | 13 Dec 2025 17:50 – 28 Oct 2026 23:59 |
| ERA5-Land reanalysis | Hourly model-based variables for the grid cell containing the orchard (12.65005786°N, 102.25046770°E, cell size about 0.1°) | 13 Dec 2025 00:00 – 28 Oct 2026 21:00 (local time) |
| NDVI | Mean NDVI and cloud percentage per satellite acquisition, with an RGB image and an NDVI heatmap for each | 4 Jan 2019 – 29 Sep 2026 (69 acquisitions fall in the VPD period) |
 
VPD was computed as the difference between saturation and actual vapor pressure (see section 5). The two VPD sources are **not expected to be identical** and neither is treated as ground truth.
