# Beta Bank Customer Churn Prediction

## Business Question

Can Beta Bank identify customers likely to leave while achieving a test F1 score of at least 0.59?

## Data and Target

- Dataset: `data/Churn.csv`
- Scale: 10,000 customers; 909 missing `Tenure` values are handled in the pipeline
- Target: `Exited` (`1` = customer left)

## Methodology

The notebook compares baseline classifiers and imbalance treatments before building a fold-safe pipeline with median imputation, scaling, one-hot encoding, oversampling, Random Forest classification, five-fold cross-validation, and out-of-fold threshold selection. Identifiers are excluded from modeling, and the test set remains untouched until the final evaluation.

## Principal Result and Conclusion

The final Random Forest uses 150 trees, `max_depth=8`, `min_samples_leaf=2`, a 0.75 oversampling ratio, and a 0.495 threshold. It achieved **test F1 0.6473**, **ROC-AUC 0.8714**, **recall 0.6855**, **precision 0.6132**, and **accuracy 0.8480**, detecting 279 of 407 churners. It exceeds the F1 requirement and can support risk-ranked retention outreach. Campaign-value estimates in the notebook are illustrative because observed campaign economics are not available.

[Open the notebook](beta_bank_churn_prediction.ipynb)

## Run Locally

From this project directory, after installing the root requirements:

```bash
jupyter lab beta_bank_churn_prediction.ipynb
```
