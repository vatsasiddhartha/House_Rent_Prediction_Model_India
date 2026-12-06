# House Rent Prediction

A machine learning model that predicts monthly house rent from basic property details, served as a simple API so apps can plug it in.

> Status: in progress (started Dec 2026). This file is the plan. Checkboxes get ticked as I finish each step.

## Live plan tracker

[![Open tracker](https://img.shields.io/badge/Open-Plan%20Tracker-c96442?style=for-the-badge)](https://YOUR-USERNAME.github.io/house-rent-prediction/)

An interactive page with working checkboxes and a progress bar. GitHub READMEs cannot run animations or clickable checkboxes, so the tracker is hosted on GitHub Pages.

## Problem

Renters and owners often do not know what a fair rent is. This project predicts rent from details like city, size, BHK, bathrooms and furnishing, and gives a realistic price range.

## Who this helps

Any app that deals with rentals or needs a quick rent estimate can use this model through the API, for example:

- House-search and rental apps (such as Housing.com)
- Commission-free and marketplace apps (such as Trust app) that want to help users price a rental fairly
- Property listing sites that want a suggested rent for new listings
- Tenants and owners checking a rent before they agree to it

How they could use it:
1. Suggest a rent to an owner when a listing is created.
2. Show a tenant whether a listed rent looks reasonable next to the model estimate.
3. Score many listings at once through a batch call.

## Planned API

| Endpoint | Input | Output |
|---|---|---|
| `POST /predict-rent` | property details | predicted rent + low/high range |
| `POST /predict-batch` | list of property details | list of predictions |
| `GET /model-info` | none | model version, features, validation MAE |
| `GET /health` | none | status |

Example request (draft, final fields depend on the dataset):

```json
{
  "city": "Delhi",
  "bhk": 2,
  "size_sqft": 900,
  "bathrooms": 2,
  "furnishing": "semi-furnished"
}
```

Example response (draft):

```json
{
  "predicted_rent": 28500,
  "range": [24000, 33000],
  "model_version": "v1"
}
```

## Roadmap

### Phase 1: Data
- [ ] Pick a public India house-rent dataset (check licence and columns)
- [ ] Load, inspect and clean (missing values, outliers, wrong types)
- [ ] EDA notebook: rent by city, size, BHK, furnishing

### Phase 2: Baseline
- [ ] Train/validation split
- [ ] Baseline 1: predict the mean rent
- [ ] Baseline 2: Decision Tree with tuned `max_leaf_nodes`
- [ ] Record validation MAE in rupees

### Phase 3: Better model
- [ ] sklearn Pipeline: imputing + categorical encoding + model
- [ ] Cross-validation
- [ ] Random Forest and XGBoost, compared against the baselines
- [ ] Feature engineering (for example rent per sqft by area)

### Phase 4: Error analysis
- [ ] Where is the model most wrong (city, size, furnishing)?
- [ ] Residual plots and the 3 worst predictions explained
- [ ] Write limitations

### Phase 5: API and deploy
- [ ] FastAPI app with the endpoints above and Pydantic validation
- [ ] Save and load the trained pipeline (joblib)
- [ ] Tests for each endpoint
- [ ] Dockerfile and a live link (Render or Hugging Face Spaces)

### Phase 6: Polish
- [ ] Results table filled in
- [ ] Demo GIF and usage example in this README
- [ ] requirements.txt and clean repo structure

## Results (to fill)

| Model | Validation MAE (INR) | Notes |
|---|---|---|
| Mean baseline | TBD | |
| Decision Tree | TBD | |
| Random Forest | TBD | |
| XGBoost | TBD | |

## Planned repo structure

```
house-rent-prediction/
  README.md
  requirements.txt
  data/            # raw data is not committed if the licence forbids it
  notebooks/       # EDA and experiments
  src/             # training code and pipeline
  app/             # FastAPI service
  tests/
  Dockerfile
```

## Tech stack

Python, pandas, scikit-learn, XGBoost, FastAPI, Pydantic, Docker.

## Notes

- This is a portfolio project. It has no partnership with any app named above; they are examples of apps this kind of model can help.
- Trained on a public dataset, so predictions are estimates and may not match today's market.

## Author

Siddhartha
