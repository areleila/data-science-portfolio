# Leila Are — Data Science Portfolio

Master’s in Data Science, Eastern University (completed).

This repository contains four case studies exploring predictive modeling and product analytics. The focus is on choosing appropriate evaluation metrics and translating model results into decisions.

## Projects

### [Water pipe failure prediction](water-pipe-failure.ipynb)

Can asset characteristics and break history help prioritize infrastructure inspections? The notebook compares logistic regression with a random forest on 4,000 simulated assets. It evaluates discrimination, precision–recall and calibration on held-out data, then uses permutation importance to examine predictive features. Logistic regression achieved a ROC-AUC of 0.798 versus 0.778 for the random forest. A real implementation would require time-based and geographic validation.

### [Customer churn prediction](customer-churn.ipynb)

Explores how classification models can identify customers at risk of leaving. Compares logistic regression and random forest using model evaluation and calibration; the logistic model achieved a ROC-AUC of 0.762 on simulated data.

### [Financial fraud detection](financial-fraud.ipynb)

Examines classification when fraudulent transactions are rare. The analysis considers imbalanced learning, boosted trees and the trade-off between catching fraud and generating false alerts. Weighted logistic regression achieved a ROC-AUC of 0.766 on simulated data.

### [Product analytics and A/B testing](product-ab-testing.ipynb)

Uses SQL funnel analysis and statistical inference to assess a simulated product experiment. The estimated conversion lift was 2.38 percentage points (95% confidence interval: 1.21–3.55).

## Research background

**Data Science Research Assistant — Eastern University** (May 2026–Present)

Predictive analytics for water network condition assessment, including exploratory analysis, data preparation, supervised learning, visualization and sensitivity analysis.

## Run locally

```bash
pip install -r requirements.txt
jupyter lab
```

Open any notebook and run the cells in order to generate its dataset, metrics and plots.

**Tools:** Python, SQL, pandas, NumPy, scikit-learn, statistical inference and data visualization.

## Data and reproducibility

All four notebooks use simulated data and were developed with AI assistance. The reported metrics describe those simulations only; they are not production results or findings from university research. No private research records are included.
