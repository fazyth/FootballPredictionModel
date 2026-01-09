# Football Match Predictor

Predicting football match outcomes (Home Win / Draw / Away Win) using historical La Liga and Premier League data.

## Results

**55% accuracy** on the 2024/25 season (353 matches), compared to 46% if you just always pick the home team.

The model struggles with draws — it only predicted 3 all season. This is a known problem in football prediction; there's no clear signal that separates a close home win from a draw.

## Data

~5,700 matches scraped from [FBRef](https://fbref.com/) (2018-2025). Features include Elo ratings, rolling form stats, xG, and head-to-head records.

## Files

- `WebScrape.ipynb` — data collection
- `predictionModel1.ipynb` — model training and evaluation
- `datagather_clean.csv` — the dataset

## Insights

- Elo difference is by far the most predictive feature
- Adding more features didn't improve accuracy — tried XGBoost, LightGBM, more rolling windows, none beat the basic Random Forest
