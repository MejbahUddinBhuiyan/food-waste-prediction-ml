# Food Waste Amount Prediction Using Machine Learning

A machine learning project that predicts food waste in kilograms using
operational, environmental, and kitchen-related data.

## Project Overview

The project analyzes factors such as:

- Meals served
- Number of kitchen staff
- Temperature
- Humidity
- Day of the week
- Special events
- Previous food waste
- Staff experience
- Waste category

The target variable is `food_waste_kg`, making this a regression problem.

## Machine Learning Models

The following models were implemented:

- Linear Regression
- Decision Tree Regressor
- Neural Network Regressor
- K-Means Clustering

## Evaluation Metrics

The supervised models were evaluated using:

- Mean Absolute Error
- Mean Squared Error
- Root Mean Squared Error
- R² Score

## Project Structure

```text
food-waste-prediction-ml/
├── data/
├── notebooks/
├── reports/
├── requirements.txt
├── LICENSE
└── README.md
```

## Installation

Clone the repository:

git clone 
```
https://github.com/MejbahUddinBhuiyan/food-waste-prediction-ml.git
```

cd food-waste-prediction-ml

Install the dependencies:
```
pip install -r requirements.txt
```
Start Jupyter Notebook:

jupyter notebook

Open:
```
notebooks/food_waste_prediction.ipynb
```
Dataset

The dataset contains kitchen operational and environmental features used
to predict food waste in kilograms.

Authors
Mejbah Uddin Bhuiyan

### License 

This project is licensed under the MIT License.