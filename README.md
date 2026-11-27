# Religion in Spain, 2036

Individual homework: forecast of believing, belonging and practice in Spain to 2036,
by birth cohort and survey wave.

## Data
EVS (2022): EVS Trend File 1981-2017: Integrated Dataset (EVS 1981-2017).
GESIS Data Archive, Cologne. ZA7503 Data file Version 3.0.0, doi:10.4232/1.14021.
The data are NOT included (licence forbids redistribution). Download from GESIS (free registration)
and put ZA7503_v3-0-0.dta next to the notebook.

## Contents
- religion_spain_2036.ipynb: code (recoding, cohort x wave tables, forecast, back-cast, sensitivity)
- results/: tables and chart
- scenario.md: one-page scenario for general readers
- MY_FORECAST.md: my own forecast
- AI_log.md: AI-use log

## Method (short)
Weighted shares (weight S017) of: believing (F050), belonging (F025 >= 1), practice (F028 <= 3, at least monthly).
Cohorts by birth year (X002). Binomial GLM: cohort + year. Back-cast: train to 2008, predict 2017.
Three demographic scenarios for 2036. Cross-sectional data, not a panel.
