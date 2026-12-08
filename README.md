# Sales Prediction Using Multiple Linear Regression

## About the Project

Sales Prediction Using Multiple Linear Regression is a Machine Learning project that predicts product sales based on different numerical features. The project uses the Superstore dataset to understand the relationship between product quantity, discount, order month, and sales.

The model is developed using Python and the Scikit-learn library.

## Objectives

- To understand the concept of Multiple Linear Regression.
- To analyze the relationship between different features and sales.
- To build a Machine Learning model for sales prediction.
- To evaluate the performance of the model.
- To visualize actual and predicted sales.

## Dataset Description

**Dataset Name:** Sample Superstore Dataset

The dataset contains information about customer orders, products, sales, discounts, quantities, and profits.

**Selected Features:**

| Feature | Description |
|---|---|
| Quantity | Number of products ordered |
| Discount | Discount applied to the product |
| Order Month | Month in which the order was placed |

**Target Variable:**

| Variable | Description |
|---|---|
| Sales | Total sales amount |

The Order Date column is converted into a numerical Order Month feature for model training.

## Software Requirements

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Algorithm Used

### Multiple Linear Regression

Multiple Linear Regression is a supervised Machine Learning algorithm used to predict a dependent variable based on two or more independent variables.

In this project:

- Independent Variables (X): Quantity, Discount, Order Month
- Dependent Variable (Y): Sales

The model learns the relationship between these input features and sales to make predictions.

## Methodology

1. Import the required Python libraries.
2. Load the Superstore dataset.
3. Explore and understand the dataset.
4. Check for missing values.
5. Convert Order Date into a datetime format.
6. Extract the month from Order Date.
7. Select Quantity, Discount, and Order Month as independent variables.
8. Select Sales as the dependent variable.
9. Split the dataset into training and testing sets.
10. Train the Multiple Linear Regression model.
11. Predict sales using the test data.
12. Evaluate the model performance.
13. Visualize actual and predicted sales.

## Implementation

The project is implemented using the following steps:

### 1. Data Loading

The dataset is loaded using the Pandas library.

### 2. Data Preprocessing

The Order Date column is converted into datetime format, and the month is extracted as a new numerical feature called Order Month.

### 3. Feature Selection

The following features are selected:

- Quantity
- Discount
- Order Month

Sales is selected as the target variable.

### 4. Train-Test Splitting

The dataset is divided into training and testing sets to train the model and evaluate its performance on unseen data.

### 5. Model Training

The Multiple Linear Regression model is created and trained using the training dataset.

### 6. Prediction

The trained model predicts sales values using the testing dataset.

### 7. Model Evaluation

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- R² Score

### 8. Data Visualization

Graphs are used to compare actual sales values with predicted sales values.

## Evaluation Metrics

**Mean Absolute Error (MAE):**

Measures the average absolute difference between actual and predicted sales values. A lower MAE indicates better prediction accuracy.

**R² Score:**

Measures how well the model explains the variation in sales. A score closer to 1 indicates a better fit.

## Expected Outcome

The project demonstrates how Multiple Linear Regression can be used to predict sales based on quantity, discount, and order month.

It also helps understand the relationship between input features and the target variable through model evaluation and visualization.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Machine Learning

  ## Future Enhancements

- Include additional relevant features to improve prediction performance.
- Experiment with other Machine Learning algorithms.
- Improve model accuracy through feature engineering.
- Develop an interactive sales prediction application.


## Conclusion

This project provides a basic understanding of Machine Learning using Multiple Linear Regression. It demonstrates the complete process of data loading, preprocessing, feature selection, model training, prediction, evaluation, and visualization using Python.
