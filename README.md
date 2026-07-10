# Credit Card Customer Churn Analysis

## Overview
This project performs an end-to-end exploratory data analysis and predictive 
modeling on a dataset of 10,127 credit card customers to identify the key 
behavioral drivers of customer churn and provide actionable business 
recommendations for retention strategies.

## Business Problem
Customer churn is one of the most costly challenges facing financial services 
companies. Acquiring a new customer costs significantly more than retaining an 
existing one. This analysis answers the question:

**Which customers are most at risk of closing their credit card account, 
and what can the business do about it?**

## Dataset
- **Source:** BankChurners dataset (publicly available via Kaggle)
- **Size:** 10,127 customers | 21 features
- **Target variable:** Attrition_Flag (Existing Customer vs Attrited Customer)
- **Churn rate:** 16.07% (1,627 churned out of 10,127 total)

## Tools & Methods
- **Language:** Python
- **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn
- **Methods:** Exploratory Data Analysis, Feature Engineering, 
  Standard Scaling, Logistic Regression, Stratified Train/Test Split

## Key Findings

### 1. Overall Churn Rate
16% of customers churned during the analysis period, representing a 
significant retention opportunity.

![Churn Distribution](charts/01_churn_distribution.png)

### 2. High Contact Volume is a Distress Signal
Customers who contacted the bank 3 or more times in a 12-month period 
churned at **22%** compared to **10%** for low-contact customers — more 
than double the rate. Frequent contact reflects unresolved frustration, 
not loyalty.

### 3. Transaction Frequency Separates Churners from Retained Customers
Churned customers consistently showed lower transaction counts than retained 
customers, even when spending amounts were similar. How often a customer 
uses their card is a stronger retention signal than how much they spend.

![Transaction Count Distribution](charts/05_transaction_count.png)

### 4. Inactivity Drives Churn
Months of inactivity was one of the strongest positive predictors of churn 
in the logistic regression model. Customers who go quiet are customers who 
are about to leave.

![Feature Importance](charts/07_feature_importance.png)

## Predictive Model

A logistic regression classifier was trained on 8,101 customers and tested 
on 2,026 held-out customers using a stratified 80/20 split.

| Metric | Score |
| Accuracy | 81% |
| Recall (Churners) | 82% |

**Recall was prioritized as the key metric** because missing a churner is 
far more costly to the business than incorrectly flagging a retained customer 
for outreach. The model successfully identified 4 out of 5 churners before 
they left.

![Confusion Matrix](charts/06_confusion_matrix.png)

## Business Recommendations

**1. Build an Early Warning System**
Flag customers who become inactive for 60+ days AND have 2 or more recent 
contacts as high priority for retention outreach. These two signals together 
identify the most at-risk segment before churn occurs.

**2. Intervene at the Contact Center**
When a customer calls for the second time within any 6-month window, trigger 
a retention workflow — a proactive offer, a fee waiver, or an account review. 
The data shows the third contact is often the last one before a customer leaves.

**3. Incentivize Transaction Frequency Over Spend Amount**
Rewards programs that drive more frequent smaller purchases create stickier 
customers than those rewarding high single-transaction amounts. Consider 
restructuring incentives around swipe frequency rather than spend volume

## Feature Engineering
Three new behavioral features were created to capture risk signals not 
present in the raw data:

| Feature | Description |
| Trans_Utilization_Ratio | Total transaction amount divided by credit limit |
| Engagement_Score | Total relationships + months on book - inactive months |
| High_Contact | Binary flag for customers with 3+ contacts in 12 months |
