# Customer Churn Analysis
Analysis of customer behavior data to identify who is likely to cancel their subscription — and why. Then translation of the patterns into actionable business recommendations.


## Overview
Analysis of 7,043 telecom customers to identify churn drivers and retention opportunities using the IBM Telco dataset.

## Key Findings
- Overall churn rate is 26.5%
- Month-to-month contracts churn at 43% vs only 3% for two-year contracts
- Customers without Online Security or Tech Support are 2.5x more likely to churn
- Fiber optic customers churn at 42% — highest of any internet service type
- Most customers leave within the first 12 months (47.7% churn rate)

## Business Recommendations
1. Incentivise customers to upgrade from month-to-month to annual contracts
2. Bundle OnlineSecurity and TechSupport into onboarding packages
3. Investigate fiber optic service quality — high churn suggests dissatisfaction

## Tools Used
`Python` · `Pandas` · `Matplotlib` · `Seaborn` · `Scikit-learn` · `Jupyter Notebook`

## Project Structure
```
├── data/superstore.csv
├── notebooks/analysis.ipynb
├── visuals/
│   ├── 01_churn_overview.png
│   ├── 02_churn_by_contract.png
│   ├── 03_churn_by_tenure.png
│   ├── 04_churn_by_internet.png
│   ├── 05_charges_vs_churn.png
│   └── 06_service_heatmap.png
```

## How to Run
```bash
git clone https://github.com/asmaev/customer-churn-analysis
cd sales-dashboard-project
pip install pandas matplotlib seaborn
jupyter notebook notebooks/analysis.ipynb
```

## Dataset
[IBM Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)