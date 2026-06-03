# Hospital Readmission Prediction – Big Data Analysis

This project analyses a hospital readmission dataset (25,000 records, 17 features) using Python in VS Code. The goal is to identify patient subgroups and predict readmission risk.

## Key analyses performed

- **Exploratory Data Analysis (EDA)** – data cleaning, outlier detection, distribution analysis
- **Multicollinearity assessment** – Pearson correlation + VIF (Variance Inflation Factor)
- **Dimensionality reduction** – PCA (Principal Component Analysis)
- **Clustering** – K‑Means (elbow method, 4 clusters)
- **Predictive modelling** – Logistic regression (baseline)

## Key findings

- Four distinct patient clusters with different readmission risk profiles were identified
- Glucose test and A1C test showed moderate multicollinearity (VIF > 5)
- Simple logistic regression (single predictor: time in hospital) achieved only 52.4% accuracy
- Readmission is a multifactorial outcome requiring more complex models

## Files in this repository

- `hospital_readmission_analysis.ipynb` – full Python analysis
- `requirements.txt` – Python dependencies
- `figures/` – generated plots (elbow curve, clusters, ROC)

## Requirements

- Python 3.8+
- Libraries: pandas, numpy, matplotlib, seaborn, scikit‑learn, statsmodels

Install with: `pip install -r requirements.txt`

## How to run

Run the Jupyter notebook or Python script: `python hospital_readmission_analysis.py`

## Data source

Dataset is available on Kaggle: [Hospital Readmissions](https://www.kaggle.com/datasets/dubradave/hospital-readmissions)

## Author

Elvira Tarasenko