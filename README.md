# FloodGuard AI
### Explainable AI-Based Flood Risk Prediction and Early Warning System

FloodGuard AI is a Streamlit-based prototype for exploring flood risk across India. It combines live weather forecasts, historical flood records, rainfall-based risk rules, and machine-learning models to provide location-specific risk assessments and explanations.

> **Important:** FloodGuard AI is an experimental decision-support project, not an official warning service. It does not send alerts outside the application. Always follow official IMD, NDMA, and local district-authority guidance.

## Key Features

- **Location-based assessment:** Check a state, district, or a place within a selected state.
- **Short-term risk windows:** View rainfall-based risk assessments for the next 6, 12, and 24 hours.
- **Risk levels:** Low, Moderate, High, and Severe, with a 0–100 risk index.
- **Explainable results:** See the factors contributing to the assessment and suggested precautionary actions.
- **Historical flood analysis:** Explore recorded flood events from 2000–2023 and check historical dates.
- **Monthly district-level AI:** Estimates the chance of a recorded flood for a district and month using historical patterns and terrain features.
- **Telangana next-day AI:** Compares machine-learning and LSTM models for next-day flood prediction using weather and terrain inputs.
- **Model evaluation:** Displays model comparison results and project limitations.

## Technology Stack

| Area | Tools |
|---|---|
| Programming | Python |
| Web application | Streamlit |
| Data processing | Pandas, NumPy |
| Machine learning | Scikit-learn, XGBoost |
| Deep learning | PyTorch (LSTM) |
| Visualization | Plotly, Matplotlib |
| Weather and geocoding | Open-Meteo APIs |
| Data storage | CSV, JSON, NumPy files, PyTorch model weights |

## Project Structure

```text
floodguard/
├── app.py                         # Streamlit application and pages
├── requirements.txt               # Python dependencies
├── README.md                      # Project documentation
├── .streamlit/
│   └── config.toml                # Streamlit configuration
├── src/
│   ├── engine.py                  # Weather retrieval and risk scoring
│   ├── nextday.py                 # Telangana next-day ML/LSTM pipeline
│   ├── predict.py                 # Monthly district-level AI model
│   └── states.py                  # Historical flood data processing
├── data/
│   └── raw/                       # Input datasets and geographic data
├── models/
│   ├── nextday.json               # Next-day model metadata
│   └── nextday_lstm.pt            # Trained LSTM weights
├── outputs/
│   ├── state_summary.csv
│   ├── state_month_heatmap.png
│   ├── district_model_comparison.csv
│   └── nextday_comparison.csv
└── docs/
    └── report.md                  # Methodology, evaluation and limitations
```

## Installation and Setup

### 1. Prerequisites

- Python 3.10 or later is recommended.
- Internet access is required for live weather forecasts, place search, and map backgrounds.
- A virtual environment is recommended.

### 2. Download or clone the project

Open a terminal in the project directory (the directory containing `app.py` and `requirements.txt`).

### 3. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Run the application

```bash
python -m streamlit run app.py
```

Streamlit will display a local URL in the terminal. Open that URL in your browser.

## Application Pages

| Page | Description |
|---|---|
| Home | Location alert messages, 6/12/24-hour risk, explanations, and state risk map |
| Check location | Assess a selected state, district, or place |
| Flood analysis | Review historical flood records and assess a past date |
| AI model | Review model evaluation results and limitations |

## How the Risk Assessment Works

The application produces a **risk index from 0 to 100**. This score is an index, not a probability that a flood will occur.

### 1. Rainfall score

Forecast rainfall for the selected time window is converted to a 24-hour-equivalent rainfall amount using a one-third-power scaling rule. It is then compared with the rainfall categories used in the project's methodology, based on IMD thresholds.

### 2. Wet-ground and seasonal adjustment

For Moderate or High rainfall scores, the project can add 25 points when either:
- rainfall over the previous seven days is at least 150 mm; or
- the monthly AI flood chance is at least 30%.

These are project-defined thresholds, not official warning thresholds.

### 3. Next-day AI adjustment

For the 24-hour window in Telangana, the next-day logistic-regression model can raise the risk index up to High. Severe risk still depends on the rainfall-based assessment.

### Risk categories

| Risk index | Level |
|---:|---|
| Below 25 | Low |
| 25–49 | Moderate |
| 50–74 | High |
| 75–100 | Severe |

## Machine-Learning Components

### Monthly district-level model (India)

The monthly model estimates whether a district has a recorded flood in a particular month. Its features include earlier flood history, recent district history, state-level monthly history, seasonality, elevation, slope, and distance to a major river.

The project report records the following test results for 2020–2023:

| Model | PR-AUC | ROC-AUC | Brier score |
|---|---:|---:|---:|
| Past average (baseline) | 0.196 | 0.735 | 0.052 |
| Logistic Regression | 0.227 | 0.768 | 0.051 |
| XGBoost | 0.222 | 0.776 | 0.051 |

### Next-day model (Telangana)

The next-day component compares Logistic Regression, Random Forest, XGBoost, and an LSTM deep-learning model. It uses rainfall, temperature, humidity, and terrain-related inputs. The evaluation uses held-out four-week blocks.

| Model | PR-AUC | ROC-AUC | Recall | Precision |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.068 | 0.847 | 0.233 | 0.058 |
| Random Forest | 0.056 | 0.867 | 0.357 | 0.050 |
| XGBoost | 0.048 | 0.857 | 0.394 | 0.050 |
| LSTM | 0.053 | 0.858 | 0.470 | 0.050 |
| Rain forecast only (baseline) | 0.044 | 0.850 | 0.269 | 0.042 |

These are the results documented in `docs/report.md`; they are not a guarantee of real-world performance. The app uses Logistic Regression in its 24-hour risk-index adjustment and shows the LSTM for comparison.

## Data Sources

The project documentation identifies these sources:

- **Weather forecasts, historical weather, and geocoding:** Open-Meteo.
- **Historical flood records:** India Flood Inventory v3, HydroSense Lab, IIT Delhi (Saharia et al., 2021, *Natural Hazards*), with three documented Hyderabad dates added manually.
- **Telangana station weather:** Telangana Open Data Portal datasets accessed through the repositories listed in `docs/report.md`.
- **District centres:** Derived from the India maps data repository listed in `docs/report.md`; some coordinates are approximate manual additions.
- **Elevation and slope:** PVLib altitude grid.
- **Major rivers:** Natural Earth data.

Please review the source datasets and their individual terms before redistribution or commercial use. The project report identifies Open-Meteo data as CC BY 4.0 and Natural Earth river data as public domain.

## Retraining Models (Optional)

Run these commands from the project root:

```bash
python src/nextday.py
python src/predict.py
```

The next-day training script writes model artifacts to `models/` and evaluation output to `outputs/`. The monthly script writes its comparison output to `outputs/`. Retraining may take time and can require additional memory, particularly for the deep-learning component.

## Known Limitations

- The next-day training data uses measured next-day rainfall with added noise as a stand-in for archived forecasts. Live forecasts may behave differently.
- The 6-hour and 12-hour assessments are rainfall-rule based; the historical flood records do not provide hourly event timing, so these windows have not been independently validated.
- Flood records may be incomplete, and district-name matching can introduce errors.
- The model does not include detailed city drainage, soil conditions, or small rivers.
- Weather forecast grids cover areas several kilometres wide and cannot identify street-level flooding.
- The next-day model is trained on Telangana data; it should not be interpreted as a validated next-day model for all of India.
- In-app alerts are not automatically sent as SMS, email, or phone notifications.
- Model metrics, thresholds, and risk levels are experimental and should not replace official forecasts or emergency instructions.

For the detailed methodology and evaluation notes, see [`docs/report.md`](docs/report.md).

## Future Enhancements

Potential extensions include integrating verified forecast archives, adding local drainage and soil information, improving district-level validation, and implementing notification delivery through an authorised alert service.

## Author / Contact

- **Author:** Saisowmya Neela
- **Contact:** neelasaisowmya27@gmail.com

---

**FloodGuard AI — Explainable flood-risk insights for awareness and research.**
