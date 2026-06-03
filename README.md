# Hospital Readmission Prediction – Big Data Analysis

This project performs a complete exploratory data analysis (EDA) pipeline on a hospital readmission dataset (25,000 records, 17 features) using Python in VS Code. The goal is to identify patient subgroups, assess multicollinearity, reduce dimensionality, cluster patients, and build a baseline predictive model for hospital readmission risk.

## Dataset description

The dataset contains 25,000 patient records with 17 clinical and demographic features. The target variable `readmitted` indicates whether a patient was readmitted to the hospital. Key features include:

- `age` – age bracket of the patient (categorical, 6 groups)
- `time_in_hospital` – length of hospital stay (1 to 14 days)
- `n_lab_procedures` – number of laboratory procedures (1 to 113)
- `n_procedures` – number of non‑laboratory procedures (0 to 6)
- `n_medications` – number of medications (1 to 79)
- `n_outpatient` – number of outpatient visits in the year before admission
- `n_inpatient` – number of inpatient visits in the year before admission
- `n_emergency` – number of emergency department visits in the year before admission
- `medical_specialty` – specialty of the admitting physician
- `diag_1`, `diag_2`, `diag_3` – primary, secondary, and additional diagnoses
- `glucose_test` – glucose serum result (high, normal, not performed)
- `A1Ctest` – A1C level result (high, normal, not performed)
- `change` – change in diabetes medication (yes/no)
- `diabetes_med` – diabetes medication prescribed (yes/no)
- `readmitted` – target variable (yes/no)

## Key analyses performed

### 1. Exploratory Data Analysis (EDA)
- Data type identification: 7 numerical, 10 categorical variables
- No missing values (dataset is exceptionally clean)
- Outlier detection using histograms and box plots

### 2. Multicollinearity assessment
- Pearson correlation matrix (no pairwise correlations > 0.7)
- Variance Inflation Factor (VIF) analysis revealed moderate multicollinearity for:
  - `glucose_test_encoded` (VIF = 11.51)
  - `n_medications` (VIF = 7.98)
  - `medical_specialty_encoded` (VIF = 6.44)
  - `n_lab_procedures` (VIF = 6.18)
  - `A1Ctest_encoded` (VIF = 5.94)

### 3. Dimensionality reduction (PCA)
- Standardised 19 numerical variables
- 15 principal components needed to explain 95% of variance

### 4. Clustering (K‑Means)
- Elbow method identified K = 4 as optimal
- Cluster distribution:
  - Cluster 0: 8,260 patients (33.0%) – readmission rate 66.1%
  - Cluster 1: 5,809 patients (23.2%) – readmission rate 30.1%
  - Cluster 2: 3,441 patients (13.8%) – readmission rate 46.8%
  - Cluster 3: 7,490 patients (30.0%) – readmission rate 39.1%

### 5. Baseline predictive model (Logistic Regression)
- Single predictor: `time_in_hospital`
- Accuracy: 52.4%
- Recall: 11.9%
- ROC‑AUC: 0.534
- Odds ratio: 1.0285 (each additional day increases readmission odds by 2.8%)

## Key findings

- Readmission is a **multifactorial outcome** not determined by any single clinical characteristic
- Four distinct patient clusters with different readmission risk profiles were identified
- Simple models (one predictor) perform only slightly better than random guessing
- More complex models (Random Forest, XGBoost, SVM) are needed for accurate prediction

## Files in this repository

- `hospital_readmission_analysis.ipynb` – full Python analysis (EDA, PCA, K‑means, logistic regression)
- `requirements.txt` – Python dependencies
- `figures/` – generated plots (histograms, box plots, elbow curve, PCA biplot, clusters, ROC curve)
- `hospital_readmission_data.csv` – anonymised dataset (source: Kaggle)

## Requirements

- Python 3.8+
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels

Install with: pip install -r requirements.txt

## How to run

Run the Jupyter notebook or Python script: python hospital_readmission_analysis.py

## Data source

The dataset is publicly available on Kaggle: https://www.kaggle.com/datasets/dubradave/hospital-readmissions

The data are fully anonymised and contain no personally identifiable information (PII).

## Author

Elvira Tarasenko
Master student in Applied Informatics and Mathematics (HSE)
PhD in Economics
