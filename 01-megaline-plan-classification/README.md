# Megaline Plan Classification

## Business Question

Can monthly customer behavior be used to recommend Megaline's Smart or Ultra plan with at least 0.75 accuracy?

## Data and Target

- Dataset: `data/users_behavior.csv`
- Scale: 3,214 customers and four behavioral features
- Target: `is_ultra` (`0` = Smart, `1` = Ultra)

## Methodology

The notebook validates the data, examines class balance, creates 60/20/20 train-validation-test splits, and compares Decision Tree, Random Forest, and scaled Logistic Regression models. The best validation model is retrained on the combined training and validation data before a single test evaluation and majority-class sanity check.

## Principal Result and Conclusion

The selected Decision Tree uses `max_depth=5`. It achieved **0.7714 test accuracy**, with **0.7273 precision**, **0.4061 recall**, and **0.5212 F1** for Ultra customers. The model exceeds the required 0.75 accuracy and the 0.6936 majority baseline, so it learns useful behavior patterns for plan recommendation; its lower Ultra recall remains an important operating tradeoff.

[Open the notebook](megaline_plan_classification.ipynb)

## Run Locally

From this project directory, after installing the root requirements:

```bash
jupyter lab megaline_plan_classification.ipynb
```
