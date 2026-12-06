# day-ahead-electricity-vol
In this project, we try to predict volatility of day-ahead electricity prices on the French market using machine learning models

## Structure

```
data/data_importation.ipynb   data download / preparation (needs an API key, not run on Colab)
data/raw/                     raw data downloaded from ENTSO-E
data/processed/               prepared dataset and its data dictionary, loaded by main.ipynb
main.ipynb                    main deliverable (runs on Google Colab)
report/                       final report (PDF, max 6 pages)
```

## Setup

```bash
uv sync                 # create .venv and install locked dependencies
cp .env.example .env    # then add your ENTSO-E API key
uv run jupyter lab      # or select .venv/bin/python as kernel in VS Code
```
