# Customer Segmentation & Churn Decision Engine

*A Production-Oriented, Decision-Aware ML System*

---

# 1. Executive Summary

Customer churn directly impacts revenue, customer lifetime value (CLV), and long-term growth. However, retention budgets are limited and must be allocated strategically.

This project builds a modular, production-style decision system that:

1. Segments customers based on behavioral patterns (RFM + engagement dynamics)
2. Predicts churn risk using time-aware supervised learning
3. Optimizes retention targeting under budget constraints
4. Quantifies expected business impact

Unlike typical churn notebooks, this system is:

* Time-aware (no data leakage)
* Cost-sensitive (budget-driven decision threshold)
* Interpretable (SHAP & coefficient analysis)
* Modular and production-ready
* Designed for business action, not just accuracy

---

# 2. Business Framing

## 2.1 Decision Being Optimized

> Which customers should we target with retention interventions under limited budget?

This is not a prediction problem — it is a **resource allocation problem**.

---

## 2.2 Cost of Errors

| Error Type     | Business Impact              |
| -------------- | ---------------------------- |
| False Positive | Wasted marketing spend       |
| False Negative | Lost customer lifetime value |

In most businesses:

* False negatives are more expensive than false positives
* Therefore recall on churners is prioritized

---

## 2.3 Business KPI Alignment

Primary objective:

Maximize retained revenue under a fixed targeting budget.

Secondary objectives:

* Improve recall@TopK
* Maintain precision above profitability threshold
* Identify high-value churners

---

# 3. Dataset & Data Reality Check

Dataset: Online Retail Transactional Dataset (UCI)

This is transactional data with timestamps, customer IDs, product information, and revenue.

---

## 3.1 Temporal Nature

Time is meaningful.

Therefore:

* Random train-test split is invalid.
* We simulate real-world prediction using time-based splitting.

---

## 3.2 Time Window Design

Feature Window → Historical behavior
Label Window → Future churn observation

Example:

Feature Window: Jan–Sep
Label Window: Oct–Dec

Churn definition:

Customer is churned if no purchase occurs within 90 days after cutoff.

This ensures no future leakage into features.

---

## 3.3 Leakage Prevention

We explicitly avoid:

* Using future transactions in feature construction
* Using full-year aggregates when predicting mid-year
* Random shuffling before splitting

This ensures deployment realism.

---

# 4. System Architecture

```
Raw Transaction Data
        ↓
Data Loader
        ↓
Feature Engineering (RFM + behavioral features)
        ↓
Customer Segmentation (KMeans)
        ↓
Churn Prediction Model (Logistic + XGBoost)
        ↓
Decision Engine (Budget-aware thresholding)
        ↓
Business Impact Simulation
```

---

# 5. Feature Engineering Strategy

Feature engineering is the most critical component of this system.

---

## 5.1 Core Features — RFM

Recency
Days since last purchase at cutoff

Frequency
Number of transactions in feature window

Monetary
Total spend in feature window

RFM is widely used in industry because it captures engagement and economic value.

---

## 5.2 Behavioral Dynamics

To move beyond basic RFM:

* Average order value
* Purchase interval mean & variance
* Spend trend slope
* Unique product count
* Category diversity
* Spend volatility

Why this matters:

Churn is not only inactivity.
It often begins with declining engagement patterns.

---

# 6. Customer Segmentation

Segmentation helps differentiate:

* High-value loyal customers
* New customers
* At-risk low engagement users
* Dormant customers

Model: KMeans

Why KMeans?

* Interpretable
* Scalable
* Industry-friendly
* Works well with normalized RFM

Clusters are post-processed into business-readable segment labels.

---

# 7. Churn Modeling

## 7.1 Baseline

Logistic Regression

Why?

* Interpretability
* Stable baseline
* Coefficient-level explainability

---

## 7.2 Advanced Model

XGBoost

Why?

* Captures non-linear interactions
* Handles skewed distributions
* Strong performance on tabular data

---

## 7.3 Class Imbalance Handling

Approaches considered:

* Class weighting
* Threshold tuning
* Precision-recall optimization

We avoid naive oversampling unless justified.

---

# 8. Evaluation Strategy

Accuracy is not optimized.

Instead, we evaluate:

* ROC-AUC
* PR-AUC
* Recall@TopK
* Revenue capture@Budget

---

## 8.1 Budget-Aware Evaluation

Instead of threshold = 0.5:

We define:

Targeting budget = 20%

We then:

Select top 20% highest risk customers
Evaluate recall and revenue captured

This simulates real marketing constraints.

---

# 9. Decision Engine

This system converts probabilities into business action.

Inputs:

* Churn probability
* Customer value
* Budget percentage

Outputs:

* List of customers to target
* Estimated revenue saved
* Precision, recall
* Retention lift

This is the core business contribution.

---

# 10. Explainability

We ensure interpretability using:

* Logistic coefficients
* SHAP values for XGBoost

This allows answering:

Why is this customer predicted to churn?

Top churn drivers typically include:

* Increasing recency
* Declining spend trend
* Low purchase diversity

---

# 11. Production Considerations

## 11.1 Deployment

In production:

* Feature pipeline runs daily
* Model scores customers weekly
* Scores stored in CRM
* Campaign auto-triggered for top risk segment

---

## 11.2 Monitoring

Key monitoring metrics:

* Feature distribution drift
* Segment distribution shift
* Calibration degradation
* Churn rate drift

---

## 11.3 Failure Modes

Possible risks:

* Seasonality shifts
* New product categories
* Inflation effects on spending
* Behavior shift due to marketing campaigns

Mitigation:

* Periodic retraining
* Drift detection
* Calibration checks

---

# 12. Assumptions

* Historical behavior predicts future churn
* Customer segments are semi-stable over short time windows
* Retention interventions have positive ROI
* Data is representative of future periods

---

# 13. Extensions & Research Directions

* Survival analysis (time-to-churn modeling)
* Uplift modeling (who responds to retention)
* Causal inference
* Real-time scoring API
* Reinforcement learning for budget allocation

---

# 14. Key Interview Talking Points

Why not random split?
→ Because time leakage invalidates real-world simulation.

Why KMeans?
→ Scalable, interpretable segmentation baseline.

Why XGBoost?
→ Handles tabular non-linearity effectively.

Why not accuracy?
→ Business impact depends on budget-aware targeting.

How would you improve it?
→ Add temporal cross-validation, uplift modeling, dynamic thresholding.

How would you deploy?
→ Batch scoring pipeline integrated with CRM, monitored via drift metrics.

---

# 15. Business Impact

This system enables:

* Strategic retention allocation
* High-value churner identification
* Budget-constrained targeting
* Revenue preservation optimization

---

# 16. Engineering Design Principles

* Modular architecture
* Reproducible experiments
* Time-aware validation
* Decision-aware evaluation
* Explainability-first design

---

# 17. Resume Summary

Designed a production-oriented customer segmentation and churn decision system using time-aware RFM feature engineering and gradient boosting; optimized retention targeting under budget constraints and simulated revenue lift under realistic marketing constraints.

---