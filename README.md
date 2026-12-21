# MISE — forecast models

The forecast models behind MISE, a bake planner for independent bakeries. The app lives in [st6rgazing/TECH-UB-24-App](https://github.com/st6rgazing/TECH-UB-24-App) and serves v2.

## Data

- **`bakery_sales.csv`:** till sales from one French bakery, January 2021 to September 2022, about 234k item rows (Kaggle "Bakery Sales").
- **`weather_paris.csv`:** hourly Paris weather for the same dates, from the Open-Meteo archive. The dataset doesn't name the city, so Paris is an assumption.

## v1: `model.py`

A linear regression of the bakery's revenue per hour.

- **Inputs:** weekday, month, weekend, temperature, rain, and the hour of day, plus the hour on weekends.
- **Test data:** a random 30% of hours.
- **Cost estimate:** it also prints a monthly cost of waste and stockouts against an average-hour baseline.

## v2: `model_v2.py`

One XGBoost model per product predicts the units sold in a day for the five best sellers: Traditional Baguette, Croissant, Pain au Chocolat, Banette and Baguette.

- **Inputs (24):**
  - weekday and month, one-hot;
  - French public holiday, and Paris Zone C school holiday;
  - mean temperature and total rain for the day;
  - week-on-week change in sales, shifted so it never sees the day it predicts.
- **Test data:** a random 30% of calendar weeks, the same weeks for every product, held out whole.
- **Training:** a further 20% of training weeks is held back for early stopping. Trees are depth 2 with a learning rate of 0.05.

## Results

These are on the 175 held-out days, using the same days for all three rows.

| | R² | Forecast error (WAPE) | Waste + stockout cost per month |
|---|---|---|---|
| Baseline: average day | 0.00 | 48% | €4,451 |
| v1 | 0.27 | 40% | €3,588 |
| **v2** | **0.64** | **25%** | **€2,312** |

- **Cost assumptions:** an unsold unit costs 50% of its price, and a missed sale costs 100% of its price.
- **Comparing v1:** v1's hourly revenue is summed to a day and split across the products by their share of revenue.
- **Where the table comes from:** the app repo's `docs/model-summary-eval.py` recomputes it.

## Run

```bash
pip install pandas numpy scikit-learn xgboost holidays requests
python model.py      # v1: fit, scores and monthly cost
python model_v2.py   # v2: scores per product
```

`model.py` downloads the weather into `weather_paris.csv` if the file is missing.

## Using v2 in the app

The app doesn't run XGBoost. From a clone of the app repo, run its exports against this repo. They write the fitted trees and the intraday sales curves to JSON, and record this repo's commit.

```bash
python tools/export_model_v2.py ../TECH-UB-24-ModelV1
python tools/export_sales_curves.py ../TECH-UB-24-ModelV1
```
