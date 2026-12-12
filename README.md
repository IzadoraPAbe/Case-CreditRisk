# Credit-Risk-and-Collections-Analysis

This repository contains an end-to-end study on **Credit Risk, Collections & Fraud** in a residential rental-guarantee portfolio using Python.

> Techs: 🐍 PYTHON 🐼 PANDAS 🔢 NUMPY 📊 MATPLOTLIB 🧪 SCIPY 🤖 SCIKIT-LEARN

---

## Start Here

This repository contains a complete, reproducible credit analysis: data-quality audit, credit-policy evaluation, probability-of-default models, collections strategy and fraud screening. 

The study covers descriptive statistics, hypothesis testing, correlation analysis, discriminant analysis and machine learning, always tied to a business decision: who to approve, how to collect and which proposals to review for fraud.

---

## Datasets Used

* `base.xlsx` : 1,000 rental proposals from 2024 (26 cities), with applicant age, rent, monthly income, credit score, approval decision, days overdue, collection channel, collection score, app usage and NPS. 

---

## Questions Answered

| Question | Script step |
| --- | --- |
| How does the current credit policy (score ≥ 500 and income ≥ 2x rent) perform, and how can it improve? | Steps 5–9 (incl. 5b, 8b) |
| Which collections strategy maximises recovery and NPS while minimising cost? | Step 11 |
| Which proposals look most like fraud, and what should be investigated? | Step 12 |
| Which new financial product could use the customer profile? | Step 10 |

---

## Pipeline

| Step | What it does | Main techniques |
| --- | --- | --- |
| 1 | Load raw data, build derived features and fraud signals | Feature engineering |
| 2 | Data-quality audit | Key checks, policy adherence, leakage check |
| 3 | Rejected proposals that show delinquency | Contract-footprint and timing tests |
| 4 | Raw vs. treated data | Robustness across three data views |
| 5 | Credit policy | Band analysis, chi-square/Fisher tests, policy simulation, sensitivity |
| 5b | Cut-off trade-off | Result vs. score cut-off, good payers lost per bad avoided, optimum per scenario |
| 6 | Delinquent vs. paying profile | Mann-Whitney, Fisher, Cramér's V, Information Value |
| 7 | Correlations | Spearman matrix, factor × outcome cross-correlation, lagged correlation |
| 8 | Probability of default | Logistic regression, decision tree, random forest; AUC, Gini, KS, Brier; deciles |
| 8b | Algorithm benchmark | Neural networks, gradient boosting, SVM, k-NN under the same cross-validation |
| 9 | Variable weights | Fisher linear discriminant analysis, Wilks' lambda, Box's M, leave-one-out |
| 10 | New product evidence | Affordability, eligibility, NPS OLS, joint-score AUC |
| 11 | Collections | Aging buckets, channel fit, contact-cost simulation |
| 12 | Fraud | Weighted rule engine and ranked review list |
| 13 | Portfolio KPIs | Delinquency, over 30/60/90, vintages |
| 14 | Prioritisation | Weighted decision matrix |
| 15 | Export | Excel workbook, charts, text log |

---

## Data Handling Principles

* **No row is dropped.** Impossible values (age 135, income of R$ 0.10 or R$ 450k, repeated IDs, incoherent ages) are kept and treated as possible fraud signals.
* **Delinquent** = `dias_atraso > 0`. Policy and model performance use approved proposals only.
* **Rejected proposals with days overdue** show no contract footprint (no "lives in property", no app use), a median of 241 days overdue versus 68 for approved, and a −0.89 correlation with credit score. Their delinquency is most likely external (bureau) debt, not a rental contract. They stay in the data, are analysed separately and are reported as a data-governance issue. Collections uses approved contracts as the main view and the full base as an alternative.
* **No target leakage in models:** collection score, collection channel and NPS are observed after delinquency and are never used as model inputs.
* **Explicit assumptions:** revenue, recovery and cost parameters are set in Step 0 and stress-tested under six scenarios.

---

## How to Run

```bash
pip install -r requirements.txt
python credit_risk_analysis.py --data data/base.xlsx --out outputs/
```

Leave-one-out validation and repeated cross-validation make the run take a few minutes.

---

## Interactive Dashboard

`dashboard/credit_dashboard.html` is a single self-contained file (no server, no external libraries). Open it in any browser.

---

## Outputs

* `outputs/case_results.xlsx` – one sheet per result table, including the hypothesis log
* `outputs/case_report.txt` – full console log of the run
* `outputs/fig_*.png` – cut-off trade-off, correlation matrix, cross-correlation, ROC curves, decision tree, LDA loadings and score distribution

---

## Key Findings

* The 2x income rule never binds (the lowest approved income is 2.65x rent); a score cut-off of 500 admits a band where 97% of contracts become delinquent.
* Income and credit score carry almost all of the separation, consistently across Information Value, correlations, random forest and discriminant analysis. Income shows signs of leakage and must be validated before it is used in policy.
* Tighter is not better: the estimated result peaks at a score cut-off of 625 (550–650 across all six economic scenarios). A cut-off of 900 still shows 3.6% delinquency, approves 6% of today's customers and loses R$ 3.9 million.
* Neural networks do not pay off here: a well-regularised network matches logistic regression (AUC 0.935 vs. 0.925, fold SD 0.05), larger or early-stopped networks degrade, and explainability is lost. Logistic regression is the decision model; random forest and gradient boosting are challengers.
* Fraud signals (incoherent age, applying in another city within 30 days) roughly double the delinquency rate.
* Among approved contracts, 90% of the overdue balance sits between 31 and 180 days, where early, digital collection is cheapest and most effective.

---

## Limitations

* 85 delinquent contracts among approved: weak effects are unstable.
* Single snapshot: no vintage curves, roll rates, cure rates or realised recovery.
* Economic figures depend on assumed fee, recovery and cost parameters.
