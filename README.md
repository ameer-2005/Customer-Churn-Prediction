# Customer Churn Prediction (Telco)

**Stack:** Python, pandas, scikit-learn, XGBoost, seaborn
**Data:** IBM Telco Customer Churn (7,043 customers, 21 features, 26.5% churn)

## Results (20% stratified hold-out set)
| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.506 | 0.786 | 0.616 | 0.842 |
| Random Forest | 0.527 | 0.799 | 0.635 | 0.842 |
| **XGBoost** | 0.516 | 0.799 | 0.627 | **0.845** |

5-fold CV ROC-AUC: 0.846 / 0.847 / 0.848. Scores are consistent, so no overfitting.

## Key findings
- Month-to-month contracts churn at 42.7% vs 2.8% for two-year contracts
- Fiber-optic customers churn at 41.9% vs 19.0% for DSL
- Customers without Tech Support churn at 41.6% vs 15.2% with it
- Electronic-check payers churn at 45.3% vs about 15-19% for other methods
- First-year customers churn at 47.4% vs 9.5% for customers with 4+ years
- High-risk band (churn probability above 0.6): 56% actual churn rate, vs 5% in the low-risk band

## Resume bullets (copy/paste)
- Built an end-to-end customer churn prediction pipeline on 7,000+ telecom customers using Python, scikit-learn and XGBoost; achieved 0.845 ROC-AUC and 80% recall on churners.
- Engineered business features (service count, avg monthly spend, new-customer and no-protection flags) and handled class imbalance with class weighting; validated with stratified 5-fold CV.
- Identified top churn drivers (month-to-month contracts, fiber-optic plans, first-year tenure, no tech support, electronic-check payment) and recommended retention actions.
- Segmented customers into risk tiers; the high-risk tier captured a 56% churn rate (vs 5% for low-risk), enabling targeted retention offers.

## Run it
```
pip install pandas numpy scikit-learn xgboost seaborn matplotlib jupyter
jupyter notebook Telco_Churn_Prediction.ipynb
```
Place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the same folder.
