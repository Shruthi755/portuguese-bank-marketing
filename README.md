# PRCP-1000 — Portuguese Bank Marketing (Term Deposit Prediction)

IABAC™ Certified Data Scientist Capstone Project

## Problem Statement

1. **Data Analysis** — Prepare a complete data analysis report on the given data.
2. **Predictive Model** — Predict which customers will subscribe to a term deposit, to help
   the bank's marketing team target the right customers.
3. **Recommendations** — Suggestions to the marketing team to increase product uptake.

## Dataset

Direct phone-call marketing campaign data from a Portuguese banking institution
(May 2008 – November 2010), 41,188 rows × 21 columns
(`bank-additional/bank-additional-full.csv`).

**Domain:** Finance / Banking

**Target:** `y` — has the client subscribed a term deposit? (yes/no)

> Note: `duration` (last call duration) is highly predictive but not known before a call is
> made, so it should be excluded from any realistic pre-call model — included here only for
> benchmarking, per the dataset's own documentation.

## Approach

- Full EDA across demographic, campaign, and macroeconomic features
- Multiple classifiers compared on ROC-AUC, F1, Precision, Recall (incl. LightGBM)
- Model Comparison Report, marketing recommendations, and Challenges Faced report in-notebook

## Repo Structure

```
notebooks/
└── portuguese_bank_marketing.ipynb   <- Full end-to-end notebook
docs/
└── problem_statement.md              <- Original project brief (full attribute dictionary)
```

## How to Run

Open `notebooks/portuguese_bank_marketing.ipynb` in Jupyter and run all cells top to bottom.

> **Known issue:** a `KeyError: 'y'` appears in one output cell — likely a load-order issue
> where the target column got dropped/renamed upstream. Fix before final submission.
