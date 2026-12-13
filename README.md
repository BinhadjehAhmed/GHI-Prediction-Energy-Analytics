# GHI Prediction & Energy Analytics

Predicting Global Horizontal Irradiance (GHI) from smart meter and weather data, and analysing how solar irradiance drives a household's grid import and export.

Group project for **EEEB4113 Data Analytics for Engineers**, Universiti Tenaga Nasional (UNITEN), Semester 2 2025/2026.

![Predicted vs actual GHI](images/01_predicted_vs_actual_ghi.png)

## Overview

This project analyses a month of half-hourly smart meter and weather data from a Malaysian residential property (February 2022, 1,344 readings). It follows the full data science workflow: cleaning, exploratory analysis, modelling, evaluation and interpretation.

**Questions answered**
- Which factors influence GHI?
- How accurately can machine learning models predict GHI?
- How does GHI affect household energy import and export?

## Key Results

Models were evaluated on a held-out test set (23 to 28 February 2022), using a chronological 80/20 split.

| Model | RMSE (W/m²) | MAE (W/m²) | R² | R² (daytime) | Skill vs persistence |
|---|---|---|---|---|---|
| Linear Regression | 148.33 | 87.11 | 0.770 | 0.501 | -1.011 |
| Decision Tree | 107.78 | 41.44 | 0.879 | 0.731 | -0.461 |
| KNN (k=10) | 93.18 | 41.64 | 0.909 | 0.799 | -0.263 |
| Random Forest | 89.41 | 34.79 | 0.917 | 0.815 | -0.212 |
| **XGBoost** | **64.86** | **28.04** | **0.956** | **0.903** | **+0.121** |

- XGBoost reduced RMSE by **56%** compared with the Linear Regression baseline.
- It was the only model to beat the naive persistence baseline (skill score above 0).

![Model comparison](images/02_model_performance_comparison.png)

## Key Findings

- **Cloud opacity is the dominant weather driver of GHI** (r = -0.76, daytime). Its effect is non-linear, so tree-based models capture it better than Linear Regression.
- **Export follows GHI almost linearly** (r = 0.78, daytime), making it a direct proxy for solar generation.
- **Import is inversely related to GHI** but never drops to zero, because of a persistent baseline household load.
- **Air temperature and relative humidity are almost perfectly anti-correlated** (r = -0.97), so air temperature was excluded from the linear models to avoid multicollinearity.

![Diurnal profile](images/03_diurnal_profile_ghi_import_export.png)

## Methodology

1. **Data cleaning**: fixed column-name typos and whitespace, converted the timestamp to datetime, and removed auxiliary columns.
2. **Missing values**: two missing Import/Export readings were filled with hour-of-day conditional means, so nighttime zeros did not bias the imputation.
3. **Data leakage control**:
   - A column labelled `NORMALISED GHI` was found to be a near-duplicate of `EXPORT` (50.1% identical values) and was dropped.
   - `EXPORT` was excluded from all feature sets.
   - The scaler was fitted on training data only.
4. **EDA**: histograms, polar wind rose, boxplots, correlation matrix, scatter plots, diurnal profiles and daily aggregates.
5. **Modelling**: five models of increasing complexity (Linear Regression, Decision Tree, KNN, Random Forest, XGBoost), with a post-processing rule that sets predictions to zero at night.
6. **Evaluation**: RMSE, MAE, R², daytime-only R², daytime MAPE and a persistence skill score.

## Repository Structure

```
.
├── GHI Prediction & Energy Analytics Project.ipynb                              # Full analysis notebook
├── GHI Prediction & Energy Analytics Project.pdf  # Written report
├── images/                                     # Plots used in this README
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl jupyter
   ```
3. Place the dataset (Excel file) in the location the notebook loads it from. The dataset is **not included** in this repository.
4. Open `Group_04.ipynb` and run all cells from top to bottom.

All models use `random_state=42` for reproducibility.

## Limitations and Future Work

- **Import is used as a feature but is itself affected by GHI.** This makes the models nowcasters rather than true forecasters. An ablation study without Import is the most important next step.
- **Only one month of data (February 2022, northeast monsoon season).** Relationships such as the importance of cloud opacity may differ in drier months.
- **The test window is only five days**, so results are sensitive to the weather in that period. Time-series cross-validation with an expanding window would give a more robust estimate.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost, Jupyter Notebook.

## Team

Group 04, Section 02T, supervised by Ir. Dr. Prajindra Sankar Krishnan.

- Abdelrahman Esameldin Soliman Adam
- Musab Omer Mahgoub Elmandi
- Mohamed Edris Braima Gadelkareem
- Binhadjeh Ahmed Tareq Rajab
