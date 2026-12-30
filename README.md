# campus-load-forecast
# MP-18.5: Short-Term Electricity Load Forecasting for a Campus

**Formal title:** Probabilistic Short-Term Electricity Load Forecasting with Exogenous Variable Attribution

Third Year B.Tech (AI & DS) Mini Project, Sanjivani University, 2026–27

**Status:** Project setup. No model has been trained yet.

## Problem
Forecast electricity demand for a campus or feeder from 15 minutes to 24 hours ahead,
using weather, calendar, holiday and occupancy information.

## Objectives
- Produce forecasts with prediction intervals that can support scheduling decisions.
- Measure how much each external input improves the forecast, at each horizon.
- Evaluate holidays and exam weeks separately.

## Datasets (planned)
- POSOCO and state load dispatch centre demand data
- Campus or building meter data, if the university provides it
- ASHRAE Great Energy Predictor data for building-level modelling
- IMD or open weather data

## Tech stack (planned)
Python, pandas, matplotlib, statsforecast, LightGBM, PyTorch (TCN or N-BEATS),
MAPIE or quantile regression.

## Approach
1. Collect and clean load, weather and calendar data.
2. Split the data by time.
3. Build simple baselines: same time yesterday and same time last week,
   using only data available when the forecast is made.
4. Train LightGBM, then a neural model.
5. Remove one input group at a time (ablation) to measure its value.

## Evaluation
- **Pinball loss:** how good the predicted quantiles are (lower is better).
- **Coverage:** how often the actual load falls inside the prediction interval.

## Results

| Model | Pinball loss | Coverage |
|---|---|---|
| Baseline | Not yet measured | Not yet measured |
| LightGBM | Not yet measured | Not yet measured |
| Neural model | Not yet measured | Not yet measured |

## How to run
Instructions will be added once the baseline code is ready.

## Limitations
No results yet. Availability of campus meter data is not confirmed.

## Team
- Bhumip Gangeshdatt Pandey

## License
MIT
