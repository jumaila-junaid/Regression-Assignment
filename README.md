# Regression Assignment

Predicting insurance charges from age, sex, BMI, children, smoker status and region (MarsTech AI, Assignment 06).

- **Dataset:** Insurance.csv (1338 rows, 7 columns)
- **Pre-processing:** get_dummies (drop_first=True), 70/30 train-test split (random_state=0), StandardScaler for models 5 to 8 (tree models are not scaled)
- **Final model:** Random Forest, 100 trees, max_depth = 4 (R2 = 0.8896)

## Results

| # | Model | Settings | Scaling | R2 score | Saved file |
| --- | --- | --- | --- | --- | --- |
| 1 | Multiple Linear Regression | - | No | 0.7909 | finalized_model_linear1.sav |
| 2 | SVR | linear kernel, C = 1 | No | -0.1126 | finalized_model_linear2.sav |
| 3 | SVR | linear kernel, C = 1000 | No | 0.6336 | finalized_model_linear3.sav |
| 4 | SVR | linear kernel, C = 10000 | No | 0.7446 | finalized_model_linear4.sav |
| 5 | SVR | rbf kernel, C = 10000 | Yes | 0.8653 | finalized_model_rbf5.sav |
| 6 | SVR | poly kernel, C = 10000 | Yes | 0.8568 | finalized_model_poly6.sav |
| 7 | SVR | rbf kernel, C = 100000 | Yes | 0.8523 | finalized_model_rbf7.sav |
| 8 | SVR | rbf kernel, C = 1000 | Yes | 0.7099 | finalized_model_rbf8.sav |
| 9 | Decision Tree | default | No | 0.6888 | finalized_model_dt9.sav |
| 10 | Decision Tree | max_depth = 4 | No | 0.8837 | finalized_model_dt10.sav |
| 11 | Decision Tree | max_depth = 4, min_samples_leaf = 10 | No | 0.8848 | finalized_model_dt11.sav |
| 12 | Random Forest | 10 trees | No | 0.8329 | finalized_model_rf12.sav |
| 13 | Random Forest | 50 trees | No | 0.8523 | finalized_model_rf13.sav |
| 14 | Random Forest | 100 trees | No | 0.8582 | finalized_model_rf14.sav |
| 15 | Random Forest | 100 trees, max_depth = 4 | No | **0.8896** | finalized_model_rf15.sav |
| 16 | Random Forest | 100 trees, max_depth = 5 | No | 0.8830 | finalized_model_rf16.sav |

## Files

- `01_Multiple_Linear_Regression.ipynb`: Multiple Linear Regression (model 1)
- `02_SVR_Models.ipynb`: SVR models (the last model run is shown; all results are in the table above)
- `03_Decision_Tree_Models.ipynb`: Decision Tree models (the last model run is shown; all results are in the table above)
- `04_Random_Forest_Models.ipynb`: Random Forest models, including the final model 15 (the other models are in the table above)
- `Regression_Assignment_06_Insurance_Charges.pdf`: final document
- `.sav` files: the saved models
