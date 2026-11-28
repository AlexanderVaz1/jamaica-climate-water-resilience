# Forecasting Climate Risk for Water Resilience in Jamaica

**Alexander Vaz** · Data Science senior project · Wentworth Institute of Technology · Advisor: Dr. Weijie Pang

## Overview
Can historical climate observations improve monthly rainfall forecasts and advance warnings of unusually dry periods? This project compares seasonal baselines with statistical, machine learning and exploratory neural-network approaches. The final poster focuses on rainfall regression and three-month rainfall-deficit classification.

## Main findings
- Six-month January-origin Gradient Boosting forecasts: RMSE 32.08 mm versus 34.60 mm for 30-year climatology (7.3% reduction), R² 0.402, 30 predictions from five origins.
- Validation-selected 1-, 3- and 12-month models did not outperform climatology on 2021–2025.
- Three-month deficit warnings did not outperform climatology among validation-selected models (Brier scores 0.230, 0.230, 0.248 at the three tested leads).

## Run
Python 3.11+ recommended. From the repository root:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python final_analysis.py
# Optional: refit original models instead of using archived predictions
python final_analysis.py --refit
```

The default command recreates the three quantitative charts and summary CSVs in `generated/figures/` using archived predictions/scores. Chart styling is recreated, not pixel-identical to the poster. Refit writes new results separately; it does not overwrite the archived evidence. Earlier SARIMA, Holt-Winters, LSTM and GRU experiments are provided as historical scripts/results, not part of the three final poster charts; those scripts may need path adjustments and extra dependencies (statsmodels, scipy, torch, openpyxl).

## Repository layout
- `data/raw/`: original source exports, population and water infrastructure context.
- `data/processed/`: merged 912-month climate series and workbook.
- `poster/`: final PDF and editable PowerPoint (36 × 24 inches).
- `results/`: original final experiments and supplementary monthly warning test.
- `archive/`: earlier exploratory scripts and outputs, retained for transparency.
- `final_analysis.py`: consolidated reproduction of final quantitative experiments.

## Data dictionary
`date`: month; `year`, `month`: calendar fields; `pr`: precipitation (mm); `tas`, `tasmin`: temperature (°C); `cdd`, `cwd`: consecutive dry/wet days; `oni`: Oceanic Niño Index (°C anomaly); `hurs`: relative humidity (%); `sfcwind`: wind speed (m/s); `rx5day`: maximum five-day precipitation (mm). Climate records span January 1950–December 2025. Population and infrastructure files are contextual, not forecast inputs.

## Methods and limitations
Rainfall models use lagged observations and calendar features, trailing 30-year training windows and January forecast origins. Models are selected on 2016–2020 and compared on 2021–2025. Short horizons cover only the beginning of each year. R² is not percent accuracy. The warning target is a three-month rainfall total below its calendar-specific historical 20th percentile (1950–2015); Brier score measures probability error. The archived warning implementation fits by target year, so some early-year forecasts can have training labels later than their issue date. Its lead convention also includes an extra month relative to a convention counting the first forecast month as lead 1. These are methodological limitations discovered during packaging; the original results are preserved, not represented as a strictly leakage-free warning backtest. A future analysis should refit at each issue date and use a clearly defined lead convention. Repeated inspection of 2021–2025 also limits independent confirmation. National rainfall does not directly predict reservoir levels or local water shortages.

## Sources and reuse
- World Bank Climate Change Knowledge Portal, Jamaica ERA5 historical climate data: https://climateknowledgeportal.worldbank.org/
- NOAA Climate Prediction Center, Oceanic Niño Index: https://www.cpc.ncep.noaa.gov/
- Water Resources Authority Jamaica: https://www.wra.gov.jm/
- scikit-learn documentation: https://scikit-learn.org/

Population source attribution and redistribution terms for all original exports should be confirmed before making this repository public. No blanket license is assigned to third-party data. Review the poster acknowledgements placeholder before publication.
