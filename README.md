# Religion in Spain, 2036

Individual homework (Sociology): forecast of believing, belonging and practice in Spain to 2036,
by birth cohort and survey wave.

## Data
EVS (2022): EVS Trend File 1981-2017: Integrated Dataset (EVS 1981-2017).
GESIS Data Archive, Cologne. ZA7503 Data file Version 3.0.0, doi:10.4232/1.14021.
The data are NOT included (the licence forbids redistribution). Download the Stata file from GESIS
(free registration) and put ZA7503_v3-0-0.dta next to the notebook.

## Contents
- `religion_spain_2036.ipynb`: code (recoding, cohort x wave tables, forecast, back-cast, sensitivity)
- `results/`: tables (CSV) and chart (PNG)
- `scenario/scenario.md`: one-page scenario for general readers
- `MY_FORECAST.md`: my own forecast (last commit)
- `AI_log.md`: AI-use log (verbatim prompts); `AI_log_clean_format.docx`: tidied summary of the prompts, labelled as not verbatim

## Method (short)
Weighted shares (weight S017) of: believing (F050 = 1), belonging (F025 >= 1), practice (F028 <= 3, at least monthly).
Birth cohorts from X002. Binomial GLM: cohort + year. Back-cast: train on waves to 2008, predict 2017.
Three demographic scenarios for the 2036 adult population (assumptions, not an official projection).
Cross-sectional data, not a panel; the last wave is 2017.

## Main results (Spain, 2036, base scenario)
| | 2017 | 2036 | range |
|---|---|---|---|
| Believing | 68.0% | 55.6% | about 48-63% |
| Belonging | 62.5% | 46.4% | about 38-56% |
| Practice | 23.2% | 12.1% | about 7-18% |
