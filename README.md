# Almaty's Winter Smog: When It Happens, What Drives It, and Can We Predict It?

CSS 330 Final Project: From Raw Data to Data Story

Team: Aiym Suley, Altynay Aituar
Audience: Almaty Akimat, Department of Ecology

## Key findings

- **95% of winter days** exceed the WHO daily PM2.5 limit (15 µg/m³). Winter mean: 59.5 µg/m³; summer: 11.0.
- **Heating season air is 3.4× dirtier** (40.8 vs 12.0 µg/m³, Mann–Whitney p < 0.001).
- **Heating, not traffic:** weekends (p = 0.88) and public holidays (p = 0.89) are not cleaner.
- **Weather:** each 1 °C colder adds ~4% PM2.5; each mm of rain removes ~3.4%; the heating season adds ~44% at the same weather (OLS on log PM2.5, R² = 0.63).
- **Worst hours:** January, 12:00–16:00 local time (~94 µg/m³).
- **Forecast:** a Random Forest predicts next-day PM2.5 with MAE 7.04 vs 8.88 for the "tomorrow = today" baseline (−21%) and catches 83% of days above the WHO limit.

## Data sources

| Source | Data | Access | License |
|---|---|---|---|
| [OpenAQ API v3](https://docs.openaq.org) | Hourly PM2.5, sensors within 25 km of Almaty centre, 2023–2025 | REST API, free key | Per-station licenses, listed in the API response |
| [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Hourly temperature, humidity, precipitation, wind speed, cloud cover (ERA5) | REST API, no key | CC BY 4.0 |
| [python-holidays](https://pypi.org/project/holidays/) | Kazakhstan public holidays | Python package | MIT |

WHO threshold: WHO Global Air Quality Guidelines (2021), PM2.5 24-hour guideline = 15 µg/m³.

## Repository structure

```
notebooks/
  01_data_pipeline.ipynb   collection (APIs), cleaning, merge on UTC, features
  02_analysis.ipynb        statistics, tests, regression, forecasting model
data/
  pm25_raw.csv             raw PM2.5 as downloaded from OpenAQ
  weather_raw.csv          raw weather as downloaded from Open-Meteo
  almaty_hourly_clean.csv  cleaned and merged hourly table
  almaty_daily_clean.csv   daily table used for analysis and Power BI
  cleaning_log.csv         every cleaning step: problem, rows affected, action
  predictions_2025.csv     model predictions for the test year
  model_results.csv        baseline vs Random Forest metrics
figures/                   charts saved by 02_analysis.ipynb
dashboard/                 Power BI file (.pbix) and demo video
report/                    project report (PDF)
slides/                    presentation (PDF / PPTX)
```

## How to run

The notebooks are written for Google Colab and save everything to Google Drive (`MyDrive/css330_smog`), so a long download survives a disconnect.

1. Open `notebooks/01_data_pipeline.ipynb` in Colab.
2. Get a free API key at [explore.openaq.org](https://explore.openaq.org) and put it in `KEY = 'YOUR_OPENAQ_KEY'`.
3. Runtime → Run all. Allow Google Drive access. PM2.5 is downloaded month by month and cached in `data/`, so a second run skips months already downloaded.
4. Open `notebooks/02_analysis.ipynb` and Runtime → Run all. Charts are saved to `figures/`.

To skip the download, copy this repository's `data/` folder to `MyDrive/css330_smog/data/` and run only `02_analysis.ipynb`.

Python packages: see `requirements.txt` (all preinstalled in Colab except `holidays`, which the notebook installs).

## Data cleaning summary

| Problem | Rows | Action |
|---|---|---|
| Duplicate sensor-hours | 0 | Dropped (check kept as a safeguard) |
| Negative PM2.5 | 0 | Set to NaN (safeguard) |
| PM2.5 above 1,000 µg/m³ | 0 | Set to NaN (safeguard) |
| Missing hours | 1,945 | Gaps ≤ 3 h interpolated (171 hours) |
| Still missing after interpolation | 1,774 | Left empty: filling long gaps would invent data |
| Hours without weather after merge | 6 | Left out of weather analysis |

- A 3-year request returned HTTP 408 (timeout), so PM2.5 is downloaded month by month (~744 hours, under the 1,000-row API limit).
- Several stations per hour are combined with the median, so one broken sensor cannot distort the value.
- **Time zone:** on 1 March 2024 Kazakhstan moved from UTC+6 to UTC+5. All sources are merged on UTC and converted to Asia/Almaty time afterwards. Checked against a raw API response (19:00 UTC on 14 Jan 2025 = 00:00 local, same PM2.5 value).

## Methods

- Summary statistics, group-by by season, pivot table hour × month (heatmap), Spearman correlation.
- Tests: Shapiro–Wilk (normality), Mann–Whitney U and Welch t-test (heating vs non-heating, weekend, holiday), chi-square (season × day above WHO limit).
- OLS regression on log(PM2.5) with temperature, wind, humidity, precipitation and heating season.
- Forecast of next-day PM2.5: baseline "tomorrow = today" vs Random Forest. Train 2023–2024, test 2025, no shuffling.

## Limitations

- Residual autocorrelation (Durbin–Watson = 1.12): regression p-values are optimistic.
- Wind from a ~10 km weather grid does not capture calm air inside the Almaty basin.
- A few sensors represent the whole city; 10% of days have no usable value.
- Heating season uses fixed dates (15 Oct – 15 Apr), not the city's actual dates.
- Results show association, not causation.

## Use of AI tools

AI tools were used for help with code and wording. Every part of the code and the results was checked and can be explained by the team.
