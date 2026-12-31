# FloodGuard AI

**Explainable AI-Based Flood Risk Prediction and Early Warning System**

Author: Saisowmya Neela

FloodGuard AI shows the flood risk for Indian districts and places for the next 6, 12 or 24 hours. It explains why there is a risk and suggests what to do.

> This is a student prototype, not an official warning service. Always follow IMD and district warnings.

## Problem

Floods damage homes and roads and put lives in danger. General weather alerts often do not tell people the risk in their own area, or the reason for it.

## Features

| Page | What it does |
|---|---|
| Home | Alert for your district, risk score, reasons, rainfall chart and state risk map |
| Check location | Flood risk for a state, district and place |
| Flood analysis | Past floods from 2000 to 2023, and a check of any past date from 2010 to 2023 |
| AI model | Test results and limits |

## How to run

You need Python 3.10 or newer and an internet connection. Extract the zip, open a terminal in the `floodguard` folder, and run:

```
pip install -r requirements.txt
python -m streamlit run app.py
```

The app opens at `http://localhost:8501`. No training is needed first.

To retrain and test the models again (optional):

```
python src/predict.py
python src/nextday.py
```

## How it works

1. Get the live hourly forecast for the chosen location.
2. Compare the rain with IMD rainfall categories to get a score.
3. Raise the score if the ground is soaked or the monthly AI says it is a flood-prone month.
4. In Telangana, the 24-hour AI can also raise the score, up to High.
5. Show the risk level, reasons and actions.

| Risk score | Level |
|---|---|
| 0-24 | Low (no alert) |
| 25-49 | Moderate |
| 50-74 | High |
| 75-100 | Severe |

The score is a risk index, not a probability.

## AI models

| | Monthly AI | 24-hour AI |
|---|---|---|
| Covers | All India, by district | Telangana only |
| Inputs | Past floods, season, elevation, slope, distance to major rivers | Rain, temperature, humidity, elevation, slope, distance to major rivers |
| Models compared | Logistic Regression, XGBoost | Logistic Regression, Random Forest, XGBoost, LSTM |
| Model used | Logistic Regression | Logistic Regression (LSTM shown for comparison) |

SHAP values explain what raises or lowers each AI prediction.

## Results

PR-AUC, where higher is better:

| | Without AI | With AI |
|---|---|---|
| Monthly (tested on 2020-2023) | 0.196 | 0.227 |
| 24-hour (Telangana, 2018-2023) | 0.044 | 0.068 |

Warnings of Moderate or higher in the Telangana test:

| | Flood days caught (of 249) | Warnings given |
|---|---|---|
| Rain rules only | 97 (39%) | 3,284 |
| Rain rules + AI | 165 (66%) | 5,812 |

The AI catches more floods but gives more false alarms. Only about 3% of these warnings matched a recorded flood.

## Dataset

Files are in `data/raw`.

| File | Contents | Source |
|---|---|---|
| `India_Flood_Inventory_v3.csv` | 6,876 flood records; the app uses 2000-2023 | [India Flood Inventory](https://github.com/hydrosenselab/India-Flood-Inventory), HydroSense Lab, IIT Delhi |
| `telangana_daily_weather.csv` | Daily rain, temperature and humidity by district | Telangana Open Data Portal, via [DataVisualizationProject](https://github.com/anushavc/DataVisualizationProject) and [TELANGANA_OPENDATA_ANALYSIS](https://github.com/rajgolepu/TELANGANA_OPENDATA_ANALYSIS) |
| `district_locations.csv` | Location, elevation, slope and river distance for 614 districts | District centres from [india-maps-data](https://github.com/udit-001/india-maps-data), 16 added by hand; elevation from pvlib |
| `india_rivers.npy` | Points along major rivers | Natural Earth (public domain) |
| `District_FloodImpact.csv`, `District_FloodedArea.csv` | District flood details, used to match district names | India Flood Inventory |

Three documented Hyderabad flood dates were added by hand: 23 September 2016, and 13 and 14 October 2020. Live and past weather and place search come from [Open-Meteo](https://open-meteo.com) (CC BY 4.0, free for non-commercial use).

## Project structure

```
floodguard/
  app.py               App screens
  requirements.txt     Python libraries
  src/
    engine.py          Live weather, place search and risk score
    nextday.py         24-hour AI for Telangana
    predict.py         Monthly AI for all India
    states.py          Flood records
  data/raw/            Datasets
  models/              Saved LSTM model and settings
  outputs/             Test results
  docs/report.md       Full report
```

## Limits

- Many false alarms, and some floods are missed.
- Tested with measured rain plus noise, not real past forecasts. Real results may be worse.
- The 6 and 12-hour levels use rain rules and have not been tested.
- Flood records are incomplete, and recent years are recorded more fully.
- No city drainage, soil type or small-river data.
- Forecasts cover areas several km wide, so street-level flooding is not shown.
- Alerts appear only inside the app.

## Next steps

- Train the 24-hour AI for every state
- Reduce false alarms with better flood records and hourly local rain
- Add drainage and soil data
- Send alerts by SMS or WhatsApp

## Tools

Python, Streamlit, Pandas, scikit-learn, XGBoost, PyTorch, SHAP values and Plotly
