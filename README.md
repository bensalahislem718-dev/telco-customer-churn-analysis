# Telco Customer Churn Analysis

Exploratory analysis of customer churn for a telecom company: which customers leave, and what do they have in common?

**Notebook:** [`first_telecom.ipynb`](first_telecom.ipynb) · **Tools:** Python, pandas, matplotlib, seaborn

![Churn rate by contract and internet service](images/churn_contract_internet.png)

## Key findings
- **26.5%** of customers churned (1,869 of 7,043). Their monthly charges represent **30.5%** of the monthly revenue of the whole base.
- **Contract type is the strongest signal:** 42.7% churn on month-to-month contracts versus 2.8% on two-year contracts.
- **The first year is critical:** 47.4% churn within 12 months of tenure, versus 9.5% after four years.
- **Highest-risk profile:** month-to-month + fiber optic + 12 months of tenure or less. It is 13% of customers but 34% of all churners (70.2% churn rate).
- Customers without online security or tech support, paying by electronic check, or seniors also churn much more.

## What the notebook covers
1. Business context and objective
2. Data inspection and cleaning (type conversion, missing values, duplicates, class imbalance)
3. Churn rate by contract, tenure, charges, internet service, add-ons, profile and payment method
4. Combined views (contract x internet service, contract x tenure) and the highest-risk segment
5. Revenue impact of churn
6. Recommendations for marketing and finance, limitations and next steps


## Data
IBM Telco Customer Churn sample dataset (7,043 customers, 21 columns), available on [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and in the [IBM repository](https://github.com/IBM/telco-customer-churn-on-icp4d).

## Limitations
The analysis is descriptive: the findings are associations, not proven causes. The data is a snapshot, with no information on when customers left, on prices or on competitors.

## Next steps
Predictive model (logistic regression baseline, then gradient boosting) evaluated with recall and precision-recall because of the class imbalance, a survival analysis on tenure, and a retention A/B test on the high-risk segment.
