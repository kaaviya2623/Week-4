# 🏡 House Price Prediction – Machine Learning Mini Project

## 📌 Project Overview

This project focuses on predicting median house values using Machine Learning regression algorithms. The project uses the California Housing dataset and implements multiple regression models to compare their performance.

The objective is to understand the complete Machine Learning workflow, from data exploration and preprocessing to model training, evaluation, and saving the best-performing model.

## 🎯 Problem Statement

To develop a predictive model that estimates median house values based on housing-related features such as median income, house age, average rooms, population, and geographical location.

## 📊 Dataset Information

**Dataset:** California Housing Dataset  
**Source:** Scikit-learn built-in dataset

- Total observations: 20,640
- Input features: 8
- Target variable: `MedHouseVal`
- Problem type: Regression

### Features
- MedInc – Median income
- HouseAge – Median house age
- AveRooms – Average rooms
- AveBedrms – Average bedrooms
- Population – Population
- AveOccup – Average household occupancy
- Latitude – Geographical latitude
- Longitude – Geographical longitude

**Target:** `MedHouseVal` – Median house value, represented in units of $100,000.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## ⚙️ Project Workflow

1. Dataset loading and exploration
2. Data inspection and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature and target separation
5. Train-test splitting (80:20)
6. Model training
7. Model evaluation
8. Model comparison
9. Best model selection
10. Model serialization using Joblib

## 🤖 Machine Learning Models

Three regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## 📈 Model Evaluation Results

The models were evaluated using MAE, MSE, RMSE, and R² Score.

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Linear Regression | 0.533200 | 0.555892 | 0.745581 | 0.575788 |
| Decision Tree | 0.433488 | 0.416489 | 0.645359 | 0.682169 |
| Random Forest | 0.333124 | 0.261495 | 0.511366 | 0.800448 |

### 🏆 Best Performing Model

**Random Forest Regressor**

- MAE: 0.333124
- RMSE: 0.511366
- R² Score: 0.800448

The Random Forest model achieved the highest R² score and lowest RMSE among the three models.

## 📉 Visualizations

### 1. Actual vs Predicted House Prices

This visualization compares actual house values with the values predicted by the Random Forest model.

![Actual vs Predicted](actual_vs_predicted.png)

### 2. Model Comparison

This graph compares the RMSE values of the three regression models. A lower RMSE indicates better prediction performance.

![Model Comparison](model_comparison.png)

## 💾 Saved Model

The best-performing model was saved using Joblib.

**Model file:**

`models/best_house_price_model.pkl`

This saved model can be loaded later to generate predictions without training the model again.

## 🚀 How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/kaaviya2623/Week-4.git
```

### Step 2: Navigate to the project folder

```bash
cd Week-4/Task-1-Mini-Project
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open the Jupyter Notebook

```bash
jupyter notebook Week4_House_Price_Prediction.ipynb
```

Run the notebook cells to explore the dataset, train models, and evaluate their performance.

## 📁 Project Structure

```text
Task-1-Mini-Project/
│
├── README.md
├── Week4_House_Price_Prediction.ipynb
├── actual_vs_predicted.png
├── model_comparison.png
├── model_evaluation_results.csv
├── requirements.txt
│
└── models/
    └── best_house_price_model.pkl
```

## 📚 Learning Outcomes

- Understanding regression algorithms.
- Performing exploratory data analysis.
- Training and evaluating multiple ML models.
- Comparing regression performance metrics.
- Understanding model selection.
- Saving and reusing trained models with Joblib.

## ✅ Conclusion

This project demonstrates an end-to-end Machine Learning regression workflow using the California Housing dataset. Among the three implemented algorithms, Random Forest Regressor achieved the best performance with an R² score of 0.800448.

The project strengthened practical knowledge of data analysis, regression modelling, model evaluation, and deployment preparation using Python and Scikit-learn.

---

**Project:** Week 4 – Task 1: Mini Project  
**Domain:** Machine Learning  
**Algorithm:** Regression  
**Status:** Completed