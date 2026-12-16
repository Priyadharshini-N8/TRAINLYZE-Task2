# Car Price Prediction Using Linear & Lasso Regression

## Project Overview
This project predicts the selling price of a used car based on its details using Machine Learning regression algorithms.

The main objective is to estimate a car's selling price using features such as manufacturing year, present price, kilometers driven, fuel type, seller type, transmission, and previous owners.

## Project Objectives
- Predict used car selling prices.
- Perform data cleaning and preprocessing.
- Analyze relationships between car features and selling prices.
- Implement Linear Regression and Lasso Regression.
- Compare model performance using evaluation metrics.
- Develop an interactive prediction interface using Gradio.

## Dataset Information
**Dataset:** CarDekho Car Dataset

The dataset contains the following columns:

- Car_Name
- Year
- Selling_Price
- Present_Price
- Kms_Driven
- Fuel_Type
- Seller_Type
- Transmission
- Owner

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Gradio
- Joblib
- Google Colab

## Project Workflow
1. Import required libraries.
2. Load and understand the dataset.
3. Perform data cleaning.
4. Conduct Exploratory Data Analysis (EDA).
5. Encode categorical variables.
6. Split the dataset into training and testing sets (80:20).
7. Train Linear Regression model.
8. Train Lasso Regression model.
9. Evaluate and compare model performance.
10. Visualize actual vs predicted prices and residuals.
11. Build an interactive Gradio interface.
12. Save the trained model.

## Machine Learning Algorithms

### 1. Linear Regression
Used to predict car prices by identifying the relationship between input features and the target variable.

### 2. Lasso Regression
Uses L1 regularization to reduce unnecessary feature coefficients and help control model complexity.

## Model Evaluation Metrics
- R² Score
- Mean Absolute Error (MAE)

Both models are compared using these metrics to understand their prediction performance.

## Interactive Prediction Interface
An interactive Gradio application allows users to enter car details and receive an estimated selling price.

## Project Files
- `Trainlyze_Car_Price_Prediction.ipynb` – Complete project notebook
- `car_data.csv` – Dataset
- `car_price_model.pkl` – Saved trained model
- `feature_columns.pkl` – Saved feature column names
- `README.md` – Project documentation

## How to Run
1. Open the notebook in Google Colab.
2. Upload the dataset.
3. Run all notebook cells in order.
4. Launch the Gradio interface.
5. Enter car details to get the predicted selling price.

## Internship Details
**Organization:** TRAINLYZE Technologies  
**Program:** Machine Learning Internship  
**Task:** Task 2 – Project 1  
**Project Title:** Car Price Prediction Using Linear & Lasso Regression

## Conclusion
This project demonstrates how Machine Learning regression algorithms can be used to estimate used car selling prices. It also provides practical experience in data preprocessing, exploratory data analysis, model evaluation, and building an interactive prediction application using Gradio.
