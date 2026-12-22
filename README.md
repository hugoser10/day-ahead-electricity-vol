# Predicting the volatility of French day-ahead electricity prices

On the French electricity market, the day-ahead auction, held every day at 12:00, sets the hourly electricity prices of the next day. We predict how much these prices vary within a day, using machine learning models and only the information assumed to be available before the auction.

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

1. **Data management**: missing values and outliers are treated series by series.
2. **Target and features**: hourly data is aggregated by day (calculating multiple statistics), then lagged according to what is known before the auction.
   - Load forecasts: *D*
   - Prices and past volatility: *D-1* at the latest
   - Solar, wind, and total generation forecasts: *D-1*
   - Realised load and generation, gas price: *D-2*
   - Weather (reanalysis data used as a proxy of observed weather): *D-2*
3. **Exploratory analysis**, on the training set.
4. **Models**: an interpretable model, an ensemble model and a neural network, compared with simple benchmarks.
5. **Results**: performances of each model are compared on the test set

## Structure

```
main.ipynb                    data management, feature engineering, models, results, interpretations
data/data_importation.ipynb   downloads the data and builds data_final.csv
data/raw/                     raw data files (ENTSO-E downloads are not tracked)
data/processed/               data_final.csv, its data dictionary and intermediate data files
report/                       final report
```

## Getting started

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync                 # create .venv and install the locked dependencies
uv run jupyter lab      # or select .venv/bin/python as kernel in VS Code
```

Then run `main.ipynb`. It needs no API key and is designed to run on Google Colab too: without a local copy, the dataset is loaded from GitHub.

To rebuild the dataset with `data/data_importation.ipynb` (not needed for `main.ipynb`), run `cp .env.example .env` and add your ENTSO-E API key. The notebook downloads the ENTSO-E data itself. The gas prices and the weather data were exported manually from Investing.com and renewables.ninja: these files are included in `data/raw/investing/` and `data/raw/renewables_ninja/`.
