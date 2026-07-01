# House Price Predictor

## Project Overview

This project predicts house prices using machine learning regression models. The workflow includes Exploratory Data Analysis (EDA), data cleaning, feature engineering, model training, evaluation, and comparison to identify the best-performing model.

## Dataset

The project uses the **House Prices: Advanced Regression Techniques** dataset (`train.csv`).

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Machine Learning Models

* Linear Regression
* Random Forest Regressor
* Gradient Boosting Regressor

## Model Comparison

| Model                       | RMSE                    |
| --------------------------- | ----------------------- |
| Linear Regression           | *Enter your RMSE value* |
| Random Forest Regressor     | *Enter your RMSE value* |
| Gradient Boosting Regressor | *Enter your RMSE value* |

### Best Model

**Gradient Boosting Regressor** achieved the lowest RMSE and was selected as the final model.

## Results

* Exploratory Data Analysis (EDA)
* Data Cleaning and Preprocessing
* Model Comparison
* Feature Importance Plot
* Residual Plot

## How to Run the Project

1. Clone this repository.
2. Install the required libraries:

   ```
   pip install -r requirements.txt
   ```
3. Open `House_Price_Predictor.ipynb` in Jupyter Notebook.
4. Run all the cells in order.

## Project Reflection

This project demonstrates an end-to-end machine learning regression workflow. After comparing Linear Regression, Random Forest, and Gradient Boosting using 5-fold cross-validation and RMSE, Gradient Boosting provided the best predictive performance. The project also includes feature importance and residual analysis to better understand the model's behavior.
