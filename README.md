# AI-Based HR Analysis and Employee Attrition Prediction

An HR analytics project that analyzes 1,205 employee records across six modules, predicts which employees may leave, and shows the results in Power BI dashboards.

## Problem

HR teams often notice problems such as heavy workload, skill gaps and resignations too late. This project brings these areas together so HR can see who needs attention and what action to take.

## Dataset

The data is based on a small public dataset from Kaggle, extended with extra columns of sample data for this academic project. It does not describe a real company, so the findings show the method and are not real HR conclusions.

| Detail | Value |
|---|---|
| Employee records | 1,205 |
| Columns | 67 |
| Departments | 8 |
| Missing values | 0 |
| Attrition rate | 18.5% |

## Tools

- **Python (Google Colab):** pandas, NumPy, scikit-learn
- **Excel:** processed output used by Power BI
- **Power BI:** DAX measures and interactive dashboards

## Modules

| # | Module | Method |
|---|---|---|
| 1 | Resume screening and candidate matching | Weighted matching |
| 2 | Skill gap and training analysis | Rule-based |
| 3 | Smart workload management | Rule-based workload scoring |
| 4 | Performance analysis | Weighted scoring |
| 5 | Attrition prediction | Support Vector Machine (SVM) |
| 6 | Recognition and rewards recommendation | Weighted scoring |

## Attrition model

- SVM with RBF kernel, 36 input features
- 80/20 train-test split, grid search with 5-fold cross-validation
- Existing risk-score columns were removed to avoid data leakage

| Metric (241 test employees) | Value |
|---|---|
| Accuracy | 74.7% |
| Precision | 38.2% |
| Recall | 57.8% |
| F1 score | 0.46 |
| ROC AUC | 0.747 |

Only 18.5% of employees left, so accuracy alone is misleading: predicting "stay" for everyone would score about 81%. Recall matters more here. The model found 26 of the 45 employees who actually left.

## Key findings (sample data)

- The top reasons for leaving were high burnout, low manager support and low engagement.
- 115 employees were high risk and 321 were medium risk.
- 373 employees needed their workload reduced.

## Dashboards

The screenshots are filtered to four departments, so their totals are lower than the figures above. Employee-level tables are cropped out.

![Final dashboard](final_dashboard.png)
![Attrition dashboard](attrition_dashboard.png)

## How to run

1. Open `HR_Analysis_Six_Modules.ipynb` in Google Colab.
2. Run all cells, and choose `HR_Analytics_Six_Modules_Dataset_1.csv` when the upload box opens.
3. Open `Powerbi_HR_Analysis_Dashboard.pbix` in Power BI Desktop.

## Author

**Divya N** | MCA, Anna University
[LinkedIn](https://www.linkedin.com/in/divya-n-a85369293)
