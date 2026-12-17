# Regression Assignment

Predicting insurance charges from age, sex, BMI, children, smoker status and region (MarsTech AI, Assignment 06).

- **Dataset:** Insurance.csv (1338 rows, 7 columns)
- **Pre-processing:** get_dummies (drop_first=True), 70/30 train-test split (random_state=0), StandardScaler for models 5 to 8
- **Final model:** SVR, rbf kernel, C = 10000 (R2 = 0.8653)

## Results

| # | Model | Scaling | R2 score | Saved file |
| --- | --- | --- | --- | --- |
| 1 | Multiple Linear Regression | No | 0.7909 | finalized_model_linear1.sav |
| 2 | SVR linear, C=1 | No | -0.1126 | finalized_model_linear2.sav |
| 3 | SVR linear, C=1000 | No | 0.6336 | finalized_model_linear3.sav |
| 4 | SVR linear, C=10000 | No | 0.7446 | finalized_model_linear4.sav |
| 5 | SVR rbf, C=10000 (final) | Yes | 0.8653 | finalized_model_rbf5.sav |
| 6 | SVR poly, C=10000 | Yes | 0.8568 | finalized_model_poly6.sav |
| 7 | SVR rbf, C=100000 | Yes | 0.8523 | finalized_model_rbf7.sav |
| 8 | SVR rbf, C=1000 | Yes | 0.7099 | finalized_model_rbf8.sav |

## Files

- `01_Multiple_Linear_Regression.ipynb`: Multiple Linear Regression (model 1)
- `02_SVR_Models.ipynb`: SVR models (each model was run by changing the kernel and C in the SVR cell)
- `Regression_Assignment_06_Insurance_Charges.pdf`: final document
- `.sav` files: the saved models
