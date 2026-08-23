# Data Source Identification (Phase 2)

This document records all publicly available datasets used in the project: availability, resolution, variables, and justification.

## 1. NCRB — District-wise IPC Crimes (2017 onwards)

| Property | Details |
|---|---|
| Source | National Crime Records Bureau (NCRB), Government of India — "Crime in India" reports, accessed through the Indian Data Portal |
| Download link | https://indiadataportal.com/p/crime-statistics/r/ncrb-cii_ipc_crimes-dt-yr-aaa |
| File | `Data Integration/districtwise-ipc-crimes-2017-onwards.csv` |
| Temporal resolution | Yearly (2017–2022 in the merged dataset; portal coverage 2017 onwards) |
| Spatial resolution | District |
| Variables | IPC crime categories (murder, rape, kidnapping, rioting, human trafficking, acid attack, etc.), state/district codes, registration circles |
| License | Public government data (open access) |
| Justification | Primary target source; comprehensive district-level crime records enable multi-category joint prediction |

## 2. Weather Data (2017–2022)

| Property | Details |
|---|---|
| Source | World Weather Online |
| Download link | https://www.worldweatheronline.com/india-weather.aspx |
| File | `Data Integration/weather data 2017 to 2022(Sheet2).csv` |
| Temporal resolution | Yearly aggregates (2017–2022; provider covers 2009–2026) |
| Spatial resolution | District |
| Variables | Maximum/minimum temperature, rainfall, relative humidity, wind speed, cloud cover, atmospheric pressure |
| Collection note | Records were collected manually per district-year; the provider does not offer the required historical data as a single direct download |
| Justification | Environmental hypothesis: weather variability is a known correlate of crime incidence |

## 3. Socioeconomic Data — Census 2011

| Property | Details |
|---|---|
| Source | Census of India 2011, district-level indicators (Office of the Registrar General and Census Commissioner, India) |
| Download link | https://censusindia.gov.in/nada/index.php/catalog/6191 |
| File | `Data Integration/socioeconomic 2011.xlsx` |
| Temporal resolution | Static (2011 census snapshot; treated as a time-invariant district covariate) |
| Spatial resolution | District |
| Variables | Socioeconomic indicators (literacy, population, workforce, amenities, etc.) |
| Note | The 2011 snapshot is applied across the 2017–2022 study period (interpolated/time-invariant covariate) |
| Justification | Socioeconomic theory: deprivation, urbanization and demographic structure are established correlates of crime |

## 4. Merged Master Dataset

| Property | Details |
|---|---|
| File | `Data Integration/Master_Dataset.xlsx` (generated locally; **not committed** to this repository) |
| Records | 5,483 district-year observations before preprocessing |
| Final analysis dataset | 4,164 district-year observations, 690 districts, 18 predictors, 38 crime outputs (after cleaning/aggregation) |
| Period | 2017–2022 |
| Coverage | 36 states/UTs |
| Merge keys | `district_code`, `state_code`, `year` |

## Merging Strategy

1. Align crime and weather records on `(state, district, year)`.
2. Broadcast static Census-2011 socioeconomic variables to all years of a district.
3. Encode identifiers (`state_code`, `district_code`); produce the final long-format master table.
4. Raw inputs and processed outputs are retained **locally only** for auditability; they are not committed to this repository (see redistribution policy below).

## Licensing & Reproducibility Notes

- All sources are publicly available government/observational data, but their licenses/terms differ.
- **Redistribution policy:** no third-party or raw data — and no dataset derived from it (merged, preprocessed, split, or per-observation prediction tables) — is uploaded to this repository unless redistribution is explicitly permitted by the original data source. In particular, World Weather Online data is licensed and may not be redistributed.
- The integrated district-year dataset is available from the corresponding author on reasonable request.
  
