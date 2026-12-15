# Industrial Systems Alarms Analyzer

A Flask web application for detecting and visualizing anomalies in industrial control system alarm logs, built during my summer internship at the Indira Gandhi Centre for Atomic Research (IGCAR).

## What It Does
Operators export alarm logs as Excel workbooks (`.xlsx`) containing `DateTime`, `Value`, `Level`, `TagName`, and `SystemName`. The app runs an automated pipeline on the uploaded log and returns:
- **Time-series feature extraction:** Computes per-tag 10-second rolling statistics (`mean`, `std`, `min`, `max`, `range`) along with an FFT peak spectral magnitude feature (`scipy.fft`).
- **Unsupervised anomaly detection:** Encodes tag/system identifiers, scales features, and flags anomalous alarm events using `IsolationForest` (`contamination=0.01`).
- **Interactive diagnostics:** Projects the scaled feature space onto 2D PCA and renders an interactive Plotly scatter plot (`Normal` vs. `Anomaly`) alongside per-tag and per-system anomaly breakdowns.
- **Export:** Generates a tagged Excel file (`anomaly_<filename>.xlsx`) ready for download.

## Project Files
- `app.py` — Flask routes (`/`, `/upload`, `/download/<filename>`, `/progress`)
- `model.py` — Excel ingestion/cleaning, rolling + FFT feature engineering, Isolation Forest scoring, and Plotly PCA visualization
- `templates/` & `static/` — Web UI templates and styling
- `render.yaml` — Deployment configuration

## Running Locally
```bash
pip install flask pandas numpy scipy scikit-learn plotly openpyxl
python app.py
```
Then open `http://localhost:10000` and upload an alarm log workbook.
