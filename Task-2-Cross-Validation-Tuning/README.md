# Week 4 – Task 2: Cross-Validation & Hyperparameter Tuning

## Project Overview
This project applies cross-validation and hyperparameter tuning to improve a Random Forest Regression model using the California Housing Dataset.

## Objective
To evaluate a baseline model, apply 3-fold cross-validation, optimize hyperparameters using GridSearchCV, and compare the baseline and tuned model performance.

## Dataset
- Dataset: California Housing Dataset
- Source: Scikit-learn
- Total records: 20,640
- Input features: 8
- Target column: `MedHouseVal`

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Workflow
1. Loaded the California Housing Dataset.
2. Separated input features and target variable.
3. Split the dataset into 80% training and 20% testing data.
4. Trained a baseline Random Forest Regressor.
5. Applied 3-fold cross-validation.
6. Used GridSearchCV for hyperparameter tuning.
7. Evaluated the tuned model on the test dataset.
8. Compared baseline and tuned model performance.
9. Saved the tuned model using Joblib.

## Best Hyperparameters

| Parameter | Value |
|---|---|
| n_estimators | 150 |
| max_depth | None |
| min_samples_split | 2 |
| min_samples_leaf | 1 |

## Model Performance Comparison

| Metric | Baseline Model | Tuned Model |
|---|---:|---:|
| MAE | 0.327731 | 0.327422 |
| MSE | 0.256022 | 0.254953 |
| RMSE | 0.505986 | 0.504928 |
| R² Score | 0.804624 | 0.805440 |

The tuned model achieved approximately 0.2094% improvement in RMSE compared with the baseline model.

## Visualizations

### RMSE Comparison
![RMSE Comparison](rmse_comparison.png)

### R² Score Comparison
![R2 Comparison](r2_comparison.png)

## Cross-Validation Results
- Number of folds: 3
- Mean CV RMSE: 0.516472
- Standard deviation: 0.002870
- Best GridSearchCV RMSE: 0.516184

## Saved Model
The tuned model is saved at:

`models/best_tuned_house_price_model.pkl`

GridSearchCV results are saved in `grid_search_results.csv`.

## How to Run

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn joblib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Week4_Cross_Validation_Tuning.ipynb` and run the cells.

## Conclusion
Cross-validation helped evaluate the consistency of the baseline Random Forest model. GridSearchCV identified better hyperparameters and produced a small improvement in test RMSE and R² score. The tuned model was saved and successfully tested using Joblib.

## Learning Outcomes
- Understanding cross-validation.
- Applying GridSearchCV.
- Learning hyperparameter optimization.
- Comparing regression models using evaluation metrics.
- Saving and loading trained machine learning models.