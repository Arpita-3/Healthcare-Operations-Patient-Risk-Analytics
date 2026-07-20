# Healthcare Analytics: Hospital Operations, Patient Risk & Business Recommendations

## 📌 Overview
This project applies the full data analytics lifecycle in Python to a simulated 
hospital chain dataset, helping management understand patient admissions, 
readmissions, treatment costs, billing, pharmacy usage, lab results, and 
follow-up behavior.

## 🎯 Business Questions
- Which patient groups are high risk?
- Which departments/hospitals have higher readmission rates?
- What are the main cost drivers?
- Where are data quality issues affecting business decisions?
- What actions can reduce readmissions and improve hospital performance?

## 🗂️ Data
10 linked raw tables simulating real hospital systems:
`hospitals`, `departments`, `doctors`, `patients`, `admissions`, `treatments`, 
`billing`, `pharmacy`, `lab_results`, `followups` — spanning ~12K patients and 
30K+ admission records.

## 🛠️ Project Workflow
1. Data audit (shape, duplicates, missing values, data types, unique IDs)
2. Data understanding & table-by-table cleaning
3. Missing value handling (business-logic driven)
4. Data type correction
5. Outlier detection & treatment
6. Feature engineering (risk scores, cost aggregates, patient-level metrics)
7. Univariate, bivariate & multivariate analysis
8. Final insights and business recommendations

## 📊 Key Deliverables
- Cleaned, admission-level analytical dataset
- Hospital-level and department-level performance summaries
- High-risk patient list with risk scoring
- Business recommendations across Patient Care, Operations, Finance, and 
  Management

## 🧰 Tools Used
`pandas` · `numpy` · `matplotlib` · `seaborn`

## 💡 Key Insights
- Older and chronically ill patients drive higher admission/readmission risk
- Certain departments show elevated cost and length-of-stay, indicating a 
  need for stronger discharge planning
- A small patient subset accounts for a disproportionate share of revenue
- Bed occupancy and length of stay directly affect operational capacity

## 📁 Repo Structure
```
├── data_raw/                  # Raw input CSVs
├── Healthcare_Python_Analytics_Project.ipynb
├── high_risk_patients.csv     # Output: risk-scored patient list
└── README.md
```
