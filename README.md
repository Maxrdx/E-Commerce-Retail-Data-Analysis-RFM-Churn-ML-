# E-Commerce Retail Data: RFM Segmentation & Predictive Churn Modeling

## Project Overview
This project bridges the gap between customer metrics and corporate execution by deploying descriptive and prescriptive analytics on over 1 million rows of e-commerce transactional data. By combining behavior-driven customer clustering with supervised machine learning, this framework evaluates overall business health and surfaces exactly which clients require strategic intervention.

## Key Features & Corporate Implementation
* Data Engineering & Vector Optimization: Implemented strict data preprocessing routines, safely extracting invalid transactions and stripping missing identifiers before categorical data type transformations.
* Comprehensive RFM Analytics: Extracted unique indicators across Recency (days elapsed since active transaction), Frequency (volume of independent orders), and Monetary Value (aggregate transaction wealth).
* Supervised Churn Machine: Formulated a distinct classification threshold defining churn as a 90-day purchase absence, training an ensemble Random Forest Classifier to project real-time churn probability metrics.
* Prescriptive Decision Engine: Directly cross-referenced customer baseline values against predictive risk metrics to automate contextual segment groupings and maximize marketing ROI:
  * High Value + Low Risk: Highest Segment (Award VIP perks / early product feature access).
  * High Value + High Risk: At-Risk Assets (Deploy aggressive 20% discount retention offers).
  * Low Value + High Risk: Attrited Accounts (Allow churn naturally; minimize marketing sinkholes).

## Tech Stack
* Language: Python
* Libraries: Pandas, NumPy, Scikit-Learn, Matplotlib
* Models: Random Forest Classifier

## Strategic Business Outcomes
| Strategic Customer Segment | Actionable Recommendation | Resource Allocation |
| :--- | :--- | :--- |
| **Highest Segment** | Early Feature Access & VIP Perks | High Priority (Loyalty Building) |
| **High Value At-Risk** | 20% Discount / Direct Retention Offers | Critical Priority (Protecting Revenue) |
| **Low Value At-Risk** | Allow Churn / Suppress Ad Audiences | Low Priority (Budget Preservation) |
| **Regulars** | Standard Nurture Email Campaigns | Automated Maintenance |

## Business Impact
Moving away from generalized, costly broad-market email blasts allows marketing directors to focus margins exclusively where they prevent loss. Saving high-value customers on the edge of churn protects primary revenue pools while keeping full-price margins secure on highly engaged advocates.
