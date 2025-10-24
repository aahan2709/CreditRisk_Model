 Credit Risk Modeling – Basel II/III Compliant Framework

This repository contains a full implementation of **Basel II/III–compliant credit risk models** in Python.  
It covers **Probability of Default (PD)**, **Loss Given Default (LGD)**, and **Exposure at Default (EAD)** estimation, along with a **scorecard development and monitoring framework** designed for robust credit risk management.

---

## 🧠 Project Overview

The project replicates a modern bank’s internal rating system pipeline:
1. **PD Model:** Logistic regression with Weight of Evidence (WOE) encoding and Information Value (IV)–based variable selection.
2. **LGD Model:** Beta regression and stress-adjusted downturn scaling.
3. **EAD Model:** Credit line utilization model under stress scenarios.
4. **Validation & Monitoring:** Backtesting, stability checks (PSI, KS), and calibration plots.

All components adhere to Basel II/III regulatory guidelines on model risk management, validation frequency, and discriminatory power thresholds.

---

## ⚙️ Key Results

| Metric | Baseline | Final Model | Improvement |
|---------|-----------|-------------|--------------|
| **AUC** | 0.60 | **0.75+** | +25% |
| **Gini Coefficient** | 0.20 | **0.50+** | +30 pts |
| **Early Detection of Portfolio Risk Shifts** | – | **10–15%** deviation detected |

> The integrated monitoring system enables proactive portfolio risk management by identifying material drifts before they manifest in default rates.

---

## 🧩 Core Components

### 1. Probability of Default (PD)
- Weight of Evidence (WOE) transformation and Information Value ranking.
- Logistic regression with monotonic constraints and regularization.
- ROC/AUC, Gini, KS statistics for model discrimination.
- Platt and isotonic calibration curves.

### 2. Loss Given Default (LGD)
- Modeled via Beta regression; adjusted for downturn LGDs.
- Empirical fit validated against realized recoveries.

### 3. Exposure at Default (EAD)
- Regression-based credit line utilization estimates.
- Stress testing under macroeconomic shocks.

### 4. Model Monitoring
- **Population Stability Index (PSI)** to detect data drift.
- **KS test** and backtesting on out-of-time samples.
- **Threshold analysis** and cumulative accuracy profiles (CAP).

---

## 🧰 Tech Stack

- **Python 3.11**
- `pandas`, `numpy`, `scikit-learn`, `statsmodels`
- `matplotlib`, `seaborn`
- `pytest`, `black`, `isort` (code quality)
- JupyterLab for model interpretability notebooks
