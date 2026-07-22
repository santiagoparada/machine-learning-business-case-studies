# Machine Learning Business Case Studies

This portfolio presents three end-to-end machine-learning case studies that turn business questions into reproducible modeling decisions. The projects cover binary plan recommendation, imbalanced churn prediction, and regression-driven capital allocation under uncertainty, with an emphasis on validation discipline, interpretable metrics, and actionable conclusions.

## Portfolio at a Glance

| Case study | Business problem | ML task | Principal methods | Primary metric | Validated result | Business decision |
|---|---|---|---|---|---|---|
| Megaline | Recommend Smart or Ultra plans from monthly usage | Binary classification | Decision Tree, Random Forest, scaled Logistic Regression | Accuracy | Decision Tree test accuracy: **0.7714** | Exceeds the required 0.75 accuracy and the 0.6936 majority baseline |
| Beta Bank | Identify customers at risk of leaving | Imbalanced binary classification | Fold-safe preprocessing and oversampling, Random Forest, cross-validation, threshold selection | F1 | Test **F1: 0.6473**; ROC-AUC: 0.8714 | Exceeds the required F1 of 0.59 and supports risk-ranked retention outreach |
| OilyGiant | Select a region for a 200-well development campaign | Regression and profit-risk simulation | Linear Regression, profit modeling, 1,000-sample bootstrap | RMSE and loss probability | Region 1 RMSE: **0.893**; loss probability: **1.5%** | Select Region 1: expected profit $4.56M and risk below the 2.5% limit |

## 1. Megaline Plan Classification

**Objective.** Recommend one of Megaline's current plans—Smart or Ultra—from each customer's monthly call, minute, message, and data usage.

The dataset contains **3,214 customers**, four behavioral features, and the binary target `is_ultra`. The workflow checks data quality and class balance, creates 60/20/20 train-validation-test splits, compares Decision Tree, Random Forest, and scaled Logistic Regression models, retrains the selected model on all development data, and performs a majority-class sanity check.

The selected **Decision Tree** used `max_depth=5`. On the test set it achieved **0.7714 accuracy**, **0.7273 precision**, **0.4061 recall**, and **0.5212 F1** for Ultra customers. Its accuracy exceeds both the project requirement of 0.75 and the majority-class baseline of 0.6936, supporting its use as a plan-recommendation model while making the lower Ultra recall visible.

[Open the Megaline notebook](01-megaline-plan-classification/megaline_plan_classification.ipynb)

## 2. Beta Bank Churn Prediction

**Objective.** Predict `Exited` for **10,000 customers** while meeting the required test F1 of at least 0.59. The analysis handles 909 missing `Tenure` values inside the modeling pipeline and excludes identifier fields from prediction.

The notebook progresses from baseline models and class-balancing experiments to a fold-safe pipeline with median imputation, scaling, one-hot encoding, oversampling, Random Forest classification, five-fold cross-validation, and out-of-fold threshold selection. The final configuration uses 150 trees, `max_depth=8`, `min_samples_leaf=2`, a 0.75 minority-to-majority training ratio, and a 0.495 decision threshold.

Mean development F1 was **0.6189 ± 0.0116**. On the untouched test set, the model achieved **F1 0.6473**, **ROC-AUC 0.8714**, **recall 0.6855**, **precision 0.6132**, and **accuracy 0.8480**. It detected 279 of 407 churners. The model clears the required F1 threshold and provides a defensible ranking for retention outreach; the notebook labels its campaign-value calculation as illustrative because actual campaign economics are unavailable.

[Open the Beta Bank notebook](02-beta-bank-churn/beta_bank_churn_prediction.ipynb)

## 3. OilyGiant Region Selection

**Objective.** Choose among three regions for a $100 million campaign that evaluates 500 candidates and develops the 200 wells with the highest predicted reserves.

Each regional dataset contains **100,000 wells**, three geological features, and the reserve target `product` measured in thousand barrels. One Linear Regression model is trained per region and evaluated on a 25,000-well validation set. Profit is calculated from the true reserves of model-selected wells, and 1,000 bootstrap simulations estimate expected profit, confidence intervals, and loss risk.

Region 1 produced a validation **RMSE of 0.893 thousand barrels** versus 37.579 for Region 0 and 40.030 for Region 2. It is the only region below the 2.5% maximum loss probability: **1.5% risk**, **$4.56 million expected profit**, and a **95% bootstrap interval of $0.34 million to $8.52 million**. The resulting business recommendation is to develop **Region 1**, subject to the notebook's assumptions and limitations.

[Open the OilyGiant notebook](03-oilygiant-region-selection/oilygiant_region_selection.ipynb)

## Technical Skills Demonstrated

- Reproducible data loading, validation, preprocessing, and train-validation-test design
- Binary classification, class-imbalance strategies, cross-validation, and threshold selection
- Regression evaluation with RMSE, MAE, and R²
- Model interpretation with confusion matrices, ROC/precision-recall analysis, and permutation importance
- Business modeling with break-even analysis, profit simulation, bootstrapping, confidence intervals, and risk constraints
- Python, pandas, NumPy, Matplotlib, scikit-learn, and JupyterLab

## Repository Structure

```text
machine-learning-business-case-studies/
├── 01-megaline-plan-classification/
│   ├── data/users_behavior.csv
│   ├── megaline_plan_classification.ipynb
│   └── README.md
├── 02-beta-bank-churn/
│   ├── data/Churn.csv
│   ├── beta_bank_churn_prediction.ipynb
│   └── README.md
├── 03-oilygiant-region-selection/
│   ├── data/geo_data_0.csv
│   ├── data/geo_data_1.csv
│   ├── data/geo_data_2.csv
│   ├── oilygiant_region_selection.ipynb
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Reproduce the Analysis

```bash
git clone https://github.com/santiagoparada/machine-learning-business-case-studies.git
cd machine-learning-business-case-studies
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Run each notebook from its own project directory so its `data/...` paths resolve correctly:

```bash
cd 01-megaline-plan-classification
jupyter lab megaline_plan_classification.ipynb

# Move to the next project directory and use the same pattern:
cd ../02-beta-bank-churn
jupyter lab beta_bank_churn_prediction.ipynb

cd ../03-oilygiant-region-selection
jupyter lab oilygiant_region_selection.ipynb
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1` instead of `source .venv/bin/activate`.

## Data Note

The included CSV files are educational datasets used for these case studies. Their redistribution rights are not established in this repository; no dataset license is claimed.

## Author

**Santiago Parada** — transitioning into data science and building analytical systems for complex phenomena.

[GitHub profile](https://github.com/santiagoparada)
