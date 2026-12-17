# German Automotive Demand Forecasting

## Research project

A reproducible Python implementation of monthly new passenger-car registration forecasting in Germany, focusing on Volkswagen (VW), BMW, Mercedes-Benz and Audi. The study compares Seasonal Naive, SARIMA, Random Forest and XGBoost for one-month-ahead forecasting using MAE, RMSE and MASE. The notebook also contains exploratory data analysis and supplementary modelling.

## Dataset

- **Data provider:** Kraftfahrt-Bundesamt (KBA), Germany.
- **Dataset:** FZ Modellreihen, passenger-car new registrations by brand and model series.
- **Official data source:** https://www.govdata.de/suche/daten/fz-modellreihen
- **Original export:** 29,020 records and 37 source variables, covering January 2020–October 2026 (82 months).
- **Four-brand sample:** 6,649 model-series rows, aggregated into 328 monthly brand observations.
- **Attribution:** Kraftfahrt-Bundesamt (KBA), Flensburg, Germany.
- **Reuse licence:** Datenlizenz Deutschland – Namensnennung – Version 2.0, https://www.govdata.de/dl-de/by-2-0

The forecast target is the number of new monthly vehicle registrations in Germany.

## Repository contents

| File or folder | Description |
|---|---|
| `German-Automotive-Demand-Forecasting.ipynb` | Jupyter notebook with Python implementation, model evaluation, visualisations and saved execution outputs. |
| `SP_Modellreihen_-1745487122053736034.csv` | Source KBA data export. |
| `kba_outputs/KBA_Cleaned_Model_Series.csv` | Processed source records with standardised date and numeric fields. |
| `kba_outputs/KBA_Monthly_Registrations_328.csv` | Four-brand monthly registration panel. |
| `outputs/figures/` | Six forecasting graphs labelled with the dissertation figure numbers. |
| `outputs/tables/` | Five quantitative tables labelled with the dissertation table numbers. |
| `requirements.txt` | Python dependencies. |

## Reproduce the analysis

1. Install Python 3.10 or newer and download or clone the repository.
2. In the repository root, install dependencies: `python -m pip install -r requirements.txt`.
3. Start Jupyter Notebook or JupyterLab.
4. Open `German-Automotive-Demand-Forecasting.ipynb` and run the cells in order.
5. The notebook reads `SP_Modellreihen_-1745487122053736034.csv` and exports the cleaned source and monthly brand panel to `kba_outputs/`.

Figures and tables under `outputs/` correspond to the presented dissertation results. The figures were exported from the notebook's plot outputs and the five tables reproduce the formatted quantitative results in the dissertation.
