# Week 4 – Task 3: Machine Learning Pipeline

## Project: California Housing Price Prediction

### Objective
To build an end-to-end Machine Learning Pipeline using Scikit-learn and save the trained pipeline using Joblib.

### Dataset
California Housing Dataset
- Total Records: 20,640
- Input Features: 8
- Target: MedHouseVal

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

### Implementation Steps
1. Loaded and explored the California Housing Dataset.
2. Checked missing values and duplicate records.
3. Separated features and target variable.
4. Split the dataset into training and testing sets.
5. Applied StandardScaler for feature scaling.
6. Built a Scikit-learn Pipeline with Random Forest Regressor.
7. Trained the pipeline and generated predictions.
8. Evaluated performance using MAE, MSE, RMSE and R² Score.
9. Saved evaluation results and visualization.
10. Saved the complete pipeline using Joblib.
11. Loaded the saved pipeline and tested predictions.

### Project Files
- `Week4_ML_Pipeline.ipynb` – Complete implementation.
- `model_evaluation_results.csv` – Evaluation metrics.
- `actual_vs_predicted_pipeline.png` – Prediction visualization.
- `models/house_price_pipeline.pkl` – Saved ML pipeline.
- `requirements.txt` – Required Python libraries.

### How to Run
1. Install dependencies using `pip install -r requirements.txt`.
2. Open the Jupyter Notebook.
3. Run the cells sequentially.
4. Load the saved pipeline using Joblib.

### Conclusion
Successfully developed an end-to-end Scikit-learn Machine Learning Pipeline integrating preprocessing, model training, prediction, evaluation and model serialization using Joblib.

### Learning Outcomes
- Understanding Scikit-learn Pipelines.
- Integrating preprocessing and model training.
- Saving and loading trained ML pipelines.
- Evaluating regression models.