
# Churn Prediction Project

## Introduction

This project builds a machine learning model to predict customer churn — that is, customers who may leave a service. This helps businesses keep their customers.

## Data Preparation

- Removed duplicate rows to clean the data.  
- Converted categorical features like `country` and `gender` into numeric form using one-hot encoding.  
- Detected and handled outliers to improve data quality.  
- Scaled numeric features for better model training.  

## Data Analysis

- Used plots to understand data distributions and relationships.  
- Identified outliers with box plots.  
- Explored patterns among numeric features.  

## Model Building

- Created a neural network with multiple layers.  
- Added dropout and batch normalization to prevent overfitting.  
- Used sigmoid activation in the output layer for binary classification.  
- Compiled the model with binary cross-entropy loss and Adam optimizer.  

## Training Process

- Split data into training and testing sets.  
- Used early stopping and learning rate reduction during training to optimize results.  
- Tuned classification threshold to improve prediction quality.  

## Evaluation

- Evaluated model using precision, recall, F1-score, and accuracy.  
- Plotted ROC curve and calculated AUC to assess model’s ability to distinguish classes.  
- Generated a detailed classification report with all metrics.  

## Conclusion

This project covers the full workflow from data cleaning to training and evaluating a model for churn prediction. It provides tools to identify potential churners and helps businesses plan retention strategies.

## Dataset

The raw dataset used in this project was obtained from [Kaggle](https://www.kaggle.com/).  
