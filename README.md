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

All results below use sample data for all 1,205 employees. The screenshots are filtered to four departments, so their totals are lower. Employee-level tables are cropped out.

### 1. Resume screening and candidate matching

Compares each employee's resume with what the role needs.

- **Score:** 40% skills, 25% experience, 15% education, 10% certification, 10% last review
- **Result:** 871 strong matches, 292 moderate matches, 42 need review

![Resume screening dashboard](resume_dashboard.png)

### 2. Skill gap and training analysis

Finds the required skills each employee is missing and suggests training for each one.

- **Rule:** 0 missing = No Gap, 1 = Low, 2 = Medium, 3 or more = High
- **Result:** 402 have no gap, 410 low, 291 medium, 102 high. Problem Solving is the most common missing skill.

![Skill gap dashboard](skill_gap_dashboard.png)

### 3. Smart workload management

Finds overloaded and underutilized employees, then moves extra hours to people with free time in the same department.

- **Score:** 50% utilization, 20% pending tasks, 20% overtime, 10% missed deadlines
- **Result:** 392 overloaded, 534 balanced, 279 underutilized. The plan makes 452 transfers and brings 245 overloaded employees back within capacity.

![Workload dashboard](workload_dashboard.png)

### 4. Performance analysis

Gives each employee one performance score and ranks them within the department.

- **Score:** 25% goals, 20% productivity, 20% quality, 15% tasks, 10% attendance, 10% collaboration
- **Result:** 316 high, 744 average and 145 low performers. 547 employees achieved their target.

![Performance dashboard](performance_dashboard.png)

### 5. Attrition prediction

Predicts which employees may leave, using an SVM with an RBF kernel and 36 input features.

- **Training:** 80/20 train-test split, grid search with 5-fold cross-validation
- **Data leakage:** existing risk-score columns were removed
- **Result:** 115 high risk, 321 medium risk, 769 low risk
- **Top factors:** high burnout, low manager support, low engagement

| Metric (241 test employees) | Value |
|---|---|
| Accuracy | 74.7% |
| Precision | 38.2% |
| Recall | 57.8% |
| F1 score | 0.46 |
| ROC AUC | 0.747 |

Only 18.5% of employees left, so accuracy alone is misleading: predicting "stay" for everyone would score about 81%. Recall matters more here. The model found 26 of the 45 employees who actually left.

![Attrition dashboard](attrition_dashboard.png)

### 6. Recognition and rewards recommendation

Scores achievements, skills gained, teamwork and skill development, then suggests badges and rewards.

- **Score:** 30% achievement, 25% skill gained, 25% team player, 20% skill developer
- **Result:** 90 Excellence Awards, 224 Performance Bonuses, 440 Recognition Certificates, 451 Development Plans

![Rewards dashboard](rewards_dashboard.png)

## Final combined dashboard

Brings all six modules together and gives each employee one recommended HR action, such as reducing workload (373), assigning training (66) or having a retention conversation (52).

![Final dashboard](final_dashboard.png)

## How to run

1. Open `HR_Analysis_Six_Modules.ipynb` in Google Colab.
2. Run all cells, and choose `HR_Analytics_Six_Modules_Dataset_1.csv` when the upload box opens.
3. Open `Powerbi_HR_Analysis_Dashboard.pbix` in Power BI Desktop.

## Author

**Divya N** | MCA, Anna University
[LinkedIn](https://www.linkedin.com/in/divya-n-a85369293)
