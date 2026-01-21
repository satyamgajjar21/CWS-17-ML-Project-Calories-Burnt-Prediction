# Calories Burnt Prediction

A machine learning project that predicts the number of calories burnt during physical activity based on physiological and activity related features.  
This project demonstrates an end to end regression workflow using Python and scikit learn.

## Table of Contents
1. Overview
2. Problem Statement
3. Dataset Description
4. Features Used
5. Data Preprocessing
6. Machine Learning Model
7. Evaluation Metrics
8. How to Run the Project
9. Results
10. Technologies Used
11. Future Improvements
12. Author

## Overview
Calories burnt prediction is an important application in health and fitness analytics.  
This project builds a regression model that estimates calories burnt during exercise using personal and activity level data.

The notebook covers data exploration, preprocessing, feature analysis, model training, evaluation, and prediction.

## Problem Statement
Given user physiological data and activity related information, predict the number of calories burnt.

The target variable is a continuous numerical value representing calories burnt.

## Dataset Description
The dataset contains information related to physical activity and fitness.

Each row represents one activity session  
Each column represents a physiological or activity related attribute  
The target column represents calories burnt

## Features Used
Common features used in this project include:
1. Gender
2. Age
3. Height
4. Weight
5. Duration of activity
6. Heart rate
7. Body temperature

Categorical features are encoded before model training.

## Data Preprocessing
Data preprocessing steps include:
1. Handling missing values
2. Encoding categorical variables
3. Feature selection
4. Splitting data into training and testing sets

These steps ensure the data is suitable for machine learning models.

## Machine Learning Model
This project uses a supervised regression algorithm.

Linear Regression is used as the baseline model to predict calories burnt.

The model is chosen because:
1. It is simple and interpretable
2. It performs well on continuous target variables
3. It provides a strong baseline for fitness related prediction tasks

## Evaluation Metrics
Model performance is evaluated using:
1. Mean Absolute Error
2. Mean Squared Error
3. R squared score

These metrics help assess prediction accuracy.

## How to Run the Project
1. Clone the repository to your local system
2. Ensure Python version 3.8 or higher is installed
3. Open the notebook using Jupyter Notebook or Jupyter Lab
4. Run all cells sequentially

## Results
The trained model predicts calories burnt with reasonable accuracy.

Performance depends on feature selection, preprocessing, and model choice.

## Technologies Used
1. Python
2. NumPy
3. Pandas
4. Scikit learn
5. Matplotlib
6. Seaborn
7. Jupyter Notebook

## Future Improvements
1. Try advanced regression models such as Random Forest or Gradient Boosting
2. Perform hyperparameter tuning
3. Add feature scaling
4. Improve feature engineering
5. Use cross validation for better generalization

## Author
Satyam Gajjar
