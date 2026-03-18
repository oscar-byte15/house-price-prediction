# House Price Prediction

## Project Overview

This project aims to predict house sale prices using machine learning regression models based on property-related features such as size, quality, and structural characteristics.

The project demonstrates a complete data science workflow, including:

* Data exploration
* Data cleaning
* Feature engineering
* Model training
* Model evaluation

---

## Dataset

The dataset used is the **House Prices - Advanced Regression Techniques** dataset from Kaggle.

It contains information about residential homes, including:

* Overall quality of the house
* Living area size
* Garage capacity
* Basement area
* Number of rooms
* Year of construction
* Neighborhood

Target variable:

* **SalePrice** → house sale price

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Google Colab
* GitHub

---

## Project Structure

```
house-price-prediction/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── house_price_prediction.ipynb
│
├── data/
│   └── train.csv
│
├── images/
│
└── results/
    └── model_results.txt
```

---

## Feature Engineering

A new feature called **HouseAge** was created from `YearBuilt` to better represent the age of the property.

This transformation improves interpretability by capturing how the age of a house influences its price.

---

## Models Implemented

Two regression models were trained:

### Linear Regression

A baseline linear model.

### Random Forest Regressor

An ensemble model capable of capturing non-linear relationships.

---

## Model Performance

| Model             | MAE    | RMSE   | R²    |
| ----------------- | ------ | ------ | ----- |
| Linear Regression | 21,768 | 36,307 | 0.828 |
| Random Forest     | 18,293 | 28,711 | 0.893 |

---

## Key Findings

* House quality (`OverallQual`) and size (`GrLivArea`) are strong predictors of price.
* Random Forest significantly outperformed Linear Regression.
* Non-linear models better capture the complexity of real estate pricing.

---

## Conclusions

The Random Forest model achieved the best performance, explaining approximately 89% of the variance in house prices.

This suggests that ensemble methods are more effective than linear models for this type of dataset.

---

## Future Improvements

* Use additional features from the dataset
* Apply hyperparameter tuning
* Try Gradient Boosting / XGBoost
* Perform cross-validation
* Analyze feature importance

---

## Author

Oscar Daniel De La Cruz Jara
Software Engineer transitioning into Data Science
