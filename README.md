# Forecasting steel input prices with uncertainty, and what it means for a production decision

A small data science project on public monthly prices of **iron ore** and **steel**. It asks three questions:

1. Can these prices be forecast better than a naive "no change" baseline?
2. How uncertain are the forecasts, and are the stated intervals honest?
3. How does a production decision change when price uncertainty is simulated instead of ignored?

The work is motivated by my job as a data analyst at a steel manufacturer, where raw-material and product prices move quickly and make planning difficult. The data here are public proxies, not company data.

## Key findings

- **Iron ore behaves like a random walk.** No model beat the naive baseline in a meaningful way (best relative RMSE: 0.996).
- **The steel producer price index is partly predictable.** Ridge regression reduced the forecast error by about 20% compared with the naive baseline (relative RMSE 0.804), and the direction of the change was right in roughly 65 to 69% of months, against 50% by chance.
- **The prediction intervals were well calibrated for iron ore** (80 to 81% coverage for a nominal 80% interval) **but too narrow for steel** (73 to 74%).
- **In an illustrative production model with thin margins, adapting the plan to price scenarios was worth a lot:** keeping a plan fixed at today's prices lost about 30,000 per month on average compared with re-optimizing, and in a third of the scenarios the optimal product mix changed.

![Prices](01_prices.png)

## Data

Both series are monthly and come from FRED (Federal Reserve Bank of St. Louis):

| Series | Description | Original source |
|---|---|---|
| `PIORECRUSDM` | Global price of iron ore, US dollars per metric ton | International Monetary Fund |
| `WPU101` | Producer Price Index by Commodity: Iron and Steel | US Bureau of Labor Statistics |

The data files are not included in this repository. Download them as CSV from https://fred.stlouisfed.org/series/PIORECRUSDM and https://fred.stlouisfed.org/series/WPU101 and place them next to the notebook.

## Method

1. **Returns.** Prices are converted to monthly log returns, which makes the two series comparable and the data more stable over time.
2. **Rolling-origin evaluation.** For every month from January 2012 to the end of the data, each model is refit using only earlier months and predicts the next return. No future information is used. Models: naive (no change), drift (historical mean), autoregression on the series' own lags, ridge regression on lags of both series, and gradient boosting on lags of both series. Error is measured as RMSE relative to the naive baseline.
3. **Prediction intervals.** An 80% interval is built from the 10% and 90% quantiles of the model's last 36 out-of-sample errors. Coverage is the share of months in which the true value fell inside the interval.
4. **Price scenarios.** A block bootstrap (blocks of 3 months) resamples the joint iron ore and steel returns of the last 10 years, with the mean removed, to create 5,000 six-month price paths. Resampling blocks of consecutive months preserves volatility and the correlation between the two prices.
5. **Production decision.** A linear program (`scipy.optimize.linprog`) chooses monthly tonnes of two products to maximize margin under a furnace-hour capacity and demand limits. Product prices move with the steel scenario and material costs move with the iron ore scenario.

**The production parameters are assumptions made for illustration, not real data:**

| Product | Price per tonne | Ore cost | Other cost | Furnace hours per tonne | Max demand (tonnes) |
|---|---|---|---|---|---|
| Flat bar | 700 | 420 | 220 | 0.8 | 700 |
| Angle bar | 760 | 480 | 220 | 1.1 | 500 |

Furnace capacity: 900 hours per month.

## Results

### Forecast accuracy (one month ahead, relative to the naive baseline)

Relative RMSE below 1 means the model beats the naive baseline.

| Series | Drift | AR | Ridge (both series) | Gradient boosting |
|---|---|---|---|---|
| Iron ore | 1.012 | **0.996** | 1.004 | 1.067 |
| Steel PPI | 1.001 | 0.828 | **0.804** | 0.865 |

Share of months with the direction of change predicted correctly: steel PPI 0.65 to 0.69 for the three non-trivial models, iron ore about 0.50 to 0.52.

![Steel forecast](02_steel_forecast_interval.png)

### Interval coverage (nominal 80%)

| Series | Model | Coverage |
|---|---|---|
| Iron ore | Naive | 0.803 |
| Iron ore | AR | 0.810 |
| Steel PPI | Naive | 0.739 |
| Steel PPI | Ridge | 0.732 |

### Scenarios and decision (illustrative)

| Quantity | Value |
|---|---|
| Plan at today's prices (flat bar / angle bar, tonnes) | 700 / 309 |
| Monthly margin at today's prices | 60,545 |
| Mean margin, re-optimized for each scenario | 84,312 |
| Mean margin, plan fixed at today's prices | 54,454 |
| Mean regret of keeping the fixed plan | 29,858 |
| Share of scenarios where the optimal mix changes by more than 5% | 33% |
| Share of scenarios where angle bars should not be produced | 33% |

![Scenarios](03_scenarios.png)
![Decision](04_decision.png)

## Interpretation and caveats

- Iron ore is a traded commodity, and its price movements being unpredictable from past prices is what is usually expected. That is a result, and it is the reason the decision step uses scenarios and not a single point forecast.
- One possible explanation for the steel result, which I have **not tested**, is that the producer price index is built from survey prices that adjust with a lag, so changes are correlated from month to month. If so, part of the predictability comes from how the index is measured, not from the market itself.
- The steel intervals are too narrow. A likely reason, also untested, is that volatility changes over time and a 36-month window reacts slowly. Volatility-adjusted or conformal intervals would be a natural next step.
- "Re-optimized" assumes the scenario price is known when the plan is chosen, so it is an upper bound on the value of flexibility, not what a plant could achieve in practice.

## Limitations

- The series are US and global proxies and do not match any single plant's purchase or selling prices.
- The production parameters are illustrative assumptions.
- The scenarios assume the next months behave like the last 10 years; structural breaks are not modeled.
- Only simple models with fixed settings were compared, and no extensive tuning was done.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook steel_price_forecasting.ipynb
```

Or open the notebook in Google Colab, upload the two CSV files, and choose Runtime > Run all. The forecasting loop refits five models for every test month, so it takes a few minutes.

## Repository contents

- `steel_price_forecasting.ipynb`: the full analysis, with outputs
- the four PNG figures used above
- `requirements.txt`: Python packages

## How this project was built

I developed this project with the help of an AI assistant (Claude by Anthropic), which wrote the first version of the code. I ran it on the real data, checked the outputs, and wrote the interpretation. Any errors in the interpretation are mine.

## Data sources

- International Monetary Fund, Global price of Iron Ore [PIORECRUSDM], retrieved from FRED, Federal Reserve Bank of St. Louis.
- US Bureau of Labor Statistics, Producer Price Index by Commodity: Metals and Metal Products: Iron and Steel [WPU101], retrieved from FRED, Federal Reserve Bank of St. Louis.
