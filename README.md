# Customer Churn Prediction

An end-to-end exploratory data analysis and machine learning pipeline predicting customer churn on `customer_churn.csv` (7,043 rows, 21 columns, 26.54% churn rate).

## Key Findings (EDA)
- **Contract Type:** Month-to-month customers churn at **42.7%**, compared to **11.3%** (one-year) and **2.8%** (two-year).
- **Tenure:** Churned customers stay a median of **10 months** vs. **38 months** for retained customers.
- **Internet Service & Payment:** Fiber optic subscribers churn at **41.9%** (vs. **19.0%** DSL, **7.4%** no internet). Electronic check payers churn at **45.3%**.
- **Pricing:** Churned customers pay higher average monthly charges (**$74.44** vs. **$61.27**).

## Model Comparison (80/20 Stratified Test Split)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Gradient Boosting | 0.8020 | 0.6644 | 0.5134 | 0.5792 | **0.8453** |
| Random Forest | **0.8062** | **0.6836** | 0.5027 | 0.5794 | 0.8435 |
| Logistic Regression | **0.8062** | 0.6593 | **0.5588** | **0.6049** | 0.8422 |

**Selected Model:** Logistic Regression — nearly identical ROC-AUC to Gradient Boosting while delivering the highest recall (**55.9%**), highest F1 (**0.605**), and direct interpretability.

## Visuals
![EDA Overview](eda_overview.png)
![Model Evaluation](model_evaluation.png)
![Top Churn Drivers](churn_drivers.png)

## How to Run
1. Open `customer_churn_analysis.ipynb` in Google Colab.
2. Upload `customer_churn.csv` to the Colab Files panel.
3. Run all cells from top to bottom.
