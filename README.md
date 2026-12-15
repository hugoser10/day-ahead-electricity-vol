# Predicting the volatility of French day-ahead electricity prices

Applied Statistical Learning project (ENSAE).

The day-ahead auction, held every day at 12:00, sets the hourly electricity prices of the next day. We predict how much these prices vary within a day, using machine learning models and only the information assumed to be available before the auction.

**Target**: the log of the intraday volatility, i.e. the standard deviation of the hourly prices of delivery day *D*.

## Data

Hourly data for France, from 2015 to 2024:

| Source | Variables |
|---|---|
| [ENTSO-E Transparency Platform](https://transparency.entsoe.eu) | day-ahead prices, load, generation by type, day-ahead forecasts (load, solar, wind, total generation) |
| [renewables.ninja](https://www.renewables.ninja) | temperature, irradiance, wind speed (MERRA-2 reanalysis) |
| [Investing.com](https://www.investing.com/commodities/dutch-ttf-gas-c1-futures-historical-data) | Dutch TTF natural gas futures price |

Gas prices only start in October 2017, so the final daily dataset runs from November 2017 to December 2024. Every column is documented in `data/processed/data_dictionary.json`, along with the terms of use of each source.

## Method

`main.ipynb` contains the whole analysis, from the raw hourly dataset to the results:

1. **Cleaning**: missing values are treated series by series.
2. **Target and features**: hourly data is aggregated by day, then lagged according to what is known before the auction.
   - Prices and past volatility: *D-1* at the latest
   - Realised load and generation, gas price: *D-2*
   - Day-ahead forecasts and weather: day *D*. The observed weather stands in for a weather forecast.
3. **Exploratory analysis**, on the training set.
4. **Models**: an interpretable model, an ensemble model and a neural network, compared with simple benchmarks.

## Status

- [x] Data collection and documentation
- [x] Missing values, target, features and lags
- [ ] Outliers and leakage test
- [ ] Train / validation / test split, exploratory analysis and feature selection
- [ ] Benchmarks, models and results
- [ ] Report

## Structure

```
main.ipynb                    main deliverable: cleaning, features, models, results
data/data_importation.ipynb   downloads the data and builds data_final.csv
data/raw/                     raw files (mostly not versioned)
data/processed/               data_final.csv, its data dictionary and intermediate files
report/                       final report (PDF, max 6 pages)
```

## Getting started

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync                 # create .venv and install the locked dependencies
uv run jupyter lab      # or select .venv/bin/python as kernel in VS Code
```

Then run `main.ipynb`. It needs no API key and is designed to run on Google Colab too: without a local copy, the dataset is loaded from GitHub.

To rebuild the dataset with `data/data_importation.ipynb` (not needed for `main.ipynb`):

1. run `cp .env.example .env` and add your ENTSO-E API key;
2. place the TTF price history, exported manually from Investing.com, in `data/raw/investing/`.
