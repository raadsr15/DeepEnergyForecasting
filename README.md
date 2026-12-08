# Deep Energy Forecasting

**Forecasting Romania's hourly electricity consumption with recurrent neural networks, tested against honest baselines.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/raadsr15/DeepEnergyForecasting/blob/main/DeepEnergyForecasting.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB)
![Keras](https://img.shields.io/badge/Keras-3-D00000)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

A recurrent neural network (RNN), a long short-term memory network (LSTM) and a gated recurrent unit network (GRU) forecast Romania's national electricity consumption one hour ahead and one day ahead. Every deep model is compared with simple baselines and ridge regression on a held-out final year, with errors in megawatts and results averaged over three random seeds.

<!-- FIGURE: day-ahead forecasts for one test week. Appears after the first full run (see "Reproduce the results"). -->
![Day-ahead forecasts for one test week](figures/fig07_day_ahead_test_week.png)

## Key results

> **To be filled in from the first full run** (`outputs/results/summary.md`). The table below shows the layout.

| Task | Model | MAE (MW) | MAE spread (MW) | MAPE (%) | MAE vs best baseline (%) |
|---|---|---|---|---|---|
| Next hour | Best simple baseline | … | – | … | 0 |
| Next hour | Ridge regression | … | – | … | … |
| Next hour | RNN / LSTM / GRU | … | … | … | … |
| Day ahead | Best simple baseline | … | – | … | 0 |
| Day ahead | Ridge regression | … | – | … | … |
| Day ahead | RNN / LSTM / GRU | … | … | … | … |

MAE is the mean absolute error and MAPE the mean absolute percentage error, both on the test year. *MAE spread* is the standard deviation over the three seeds. A negative *MAE vs best baseline* means the model beats the best simple baseline.

## The question

Can deep sequence models forecast national electricity demand better than the simple rules a grid operator would use as a starting point? Two forecasting tasks are tested:

| Task | Forecast issued | Inputs | Output |
|---|---|---|---|
| **Next hour** | every hour | the last 24 hours | the coming hour |
| **Day ahead** | at midnight | the last 7 days (168 hours) | all 24 hours of the day |

## Data

[Hourly Electricity Consumption and Production in Romania](https://www.kaggle.com/datasets/stefancomanita/hourly-electricity-consumption-and-production) (Kaggle) contains hourly consumption, total production and production by source (nuclear, wind, hydroelectric, oil and gas, coal, solar and biomass), in megawatts, from January 2019. The data file is not stored in this repository; the notebook downloads it from Kaggle or asks you to upload it (see [`data/README.md`](data/README.md)).

<!-- FIGURE: weekly demand profile -->
![Average consumption by weekday and hour](figures/fig03_weekly_profile.png)

## Method

1. **A regular hourly series.** Repeated timestamps (from the autumn clock change) are averaged, and missing hours (from the spring clock change) are added. Gaps of up to 3 hours are filled by straight lines. Forecasts whose inputs or targets touch a longer gap are skipped.
2. **Inputs.** For each hour, the model gets the nine data columns plus calendar features: hour of day, day of week and day of year (as sine and cosine pairs), and a day-off flag for weekends and Romanian public holidays. It also gets the calendar of the hours being forecast.
3. **Splits by date.**
   - **Test:** the last 365 days, used once, at the end.
   - **Validation:** the 120 days before the test year, used for early stopping and choosing the ridge penalty.
   - **Training:** everything earlier.
   - **Scaling:** fitted on the training period only.
   - **Targets:** never cross into the next period.
4. **Models.**
   - **Baselines, next hour:** last hour, same hour yesterday, same hour last week.
   - **Baselines, day ahead:** yesterday's 24 hours, last week's same day.
   - **Ridge regression:** a linear model on the same input windows.
   - **RNN, LSTM and GRU:** two recurrent layers of 64 units each and a dense output layer. They use the Adam optimizer and mean squared error loss, with early stopping that keeps the best epoch. Each is trained with three seeds.
5. **Evaluation.**
   - **Metrics:** mean absolute error, root mean squared error, mean absolute percentage error and R², all computed in megawatts on the test year.
   - **Comparison:** the improvement over the best baseline.
   - **Uncertainty:** the spread across seeds.

<!-- FIGURES: test error by model, and day-ahead error by hour of the day -->
![Test error by model](figures/fig06_test_error_by_model.png)
![Day-ahead error by hour of the day](figures/fig08_day_ahead_error_by_hour.png)

## What changed from version 1

Version 1 ([the original notebook](https://github.com/raadsr15/DeepEnergyForecasting/blob/8c2ff038290b20b3acf2040f1e22859d044b29cc/electricityConsumptionAndProductioction.ipynb)) trained the same three networks for the next-hour task. Version 2 fixes its weaknesses:

| Version 1 | Version 2 |
|---|---|
| No baseline, so an R² of 0.96 could not be judged | Simple baselines and ridge regression on the same test year |
| Errors in 0–1 scaled units | Errors in megawatts and percent |
| Scaler fitted on all data, including the test period | Scaler fitted on the training period only |
| One training run per model | Three seeds per model, reported with their spread |
| Repeated and missing hours left in the series | Regular hourly series; windows with gaps skipped |
| No calendar information | Hour, weekday, season and holiday features |
| Next hour only | Next hour and day ahead |
| Fixed 20 epochs | Early stopping on a separate validation period |
| A residual plot that built an N × N array | Fixed |

## Reproduce the results

**In Google Colab (recommended):** open the notebook with the badge above, choose `Runtime > Change runtime type > T4 GPU`, then `Runtime > Run all`. Figures, tables and run details are saved in `outputs/` and downloaded as one zip file at the end. Set `QUICK = True` in the first code cell for a short check run (one seed, at most 8 epochs).

**On your own computer:**

```bash
git clone https://github.com/raadsr15/DeepEnergyForecasting.git
cd DeepEnergyForecasting
pip install -r requirements.txt
# put electricityConsumptionAndProductioction.csv in data/ (see data/README.md)
jupyter notebook DeepEnergyForecasting.ipynb
```

## Repository structure

```
DeepEnergyForecasting/
├── DeepEnergyForecasting.ipynb   # the whole study, end to end
├── data/README.md                # how to get the data file
├── figures/                      # figures from the full run
├── results/                      # result tables from the full run
├── requirements.txt
└── LICENSE
```

## Limitations

- **Data:** one country and one data set.
- **No weather:** there is no temperature input, which is one of the main drivers of demand.
- **Forecast timing:** day-ahead forecasts are issued at midnight with data up to the previous hour. Real markets close earlier, so the real task is harder.
- **Point forecasts only:** one number per hour, with no uncertainty range.
- **Limited tuning:** network sizes were not tuned, so the deep models might do better with tuning.

## License and contact

The code is under the MIT License. The data belongs to its Kaggle publisher and is used under the terms stated there.

**Raad Sharar Sharif**, MEng student in Electrical and Electronic Engineering, University of Calgary. Contact: [raadsharar7@gmail.com](mailto:raadsharar7@gmail.com)
