# OilyGiant Region Selection

## Business Question

Which region should OilyGiant develop when the chosen campaign must maximize expected profit while keeping estimated loss probability below 2.5%?

## Data and Target

- Datasets: `data/geo_data_0.csv`, `data/geo_data_1.csv`, and `data/geo_data_2.csv`
- Scale: 100,000 candidate wells per region
- Target: `product`, oil reserves in thousand barrels

## Methodology

The notebook validates each regional dataset, trains one Linear Regression model per region, and evaluates out-of-sample predictions. It then models a $100 million campaign that samples 500 candidate wells and develops the 200 highest-ranked wells. Profit uses their true reserves, and 1,000 bootstrap simulations estimate expected profit, a 95% interval, and loss probability.

## Principal Result and Conclusion

Region 1 achieved a validation **RMSE of 0.893 thousand barrels** and is the only region that meets the business risk rule. Its estimated loss probability is **1.5%**, expected campaign profit is **$4.56 million**, and the **95% bootstrap interval is $0.34 million to $8.52 million**. The final recommendation is to develop **Region 1**; Regions 0 and 2 fail the 2.5% loss-risk constraint.

[Open the notebook](oilygiant_region_selection.ipynb)

## Run Locally

From this project directory, after installing the root requirements:

```bash
jupyter lab oilygiant_region_selection.ipynb
```
