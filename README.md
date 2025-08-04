Credit Risk Modeling: PD, LGD, and EAD Estimation in Python

This repository presents a comprehensive implementation of credit risk models estimating Probability of Default (PD), Loss Given Default (LGD), and Exposure at Default (EAD) — the key components of Expected Loss (EL) under the Basel regulatory framework.

Project Objective was to develop a modular, interpretable, and statistically sound credit risk model using Python. The project follows best practices in data preparation, feature engineering, model selection, and validation for all three components of expected loss.

Key Features
PD Model: Logistic regression to estimate the likelihood of default.

LGD Model:
Stage 1: Logistic regression to predict whether any recovery occurs.
Stage 2: Linear regression to estimate recovery amount conditional on recovery.
Final LGD = 1 − (Stage 1 × Stage 2)

EAD Model: Linear regression to estimate the Credit Conversion Factor (CCF).

Validation:
PD: AUROC, KS statistic

LGD & EAD: Residual analysis, correlation with actuals

Data Handling: Dummy encoding, reference category treatment, outlier capping

Tools Used: pandas, numpy, scikit-learn, seaborn, matplotlib, pickle
