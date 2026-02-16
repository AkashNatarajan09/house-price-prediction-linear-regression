# House Price Prediction – Linear Regression

## Objective
To implement and understand Simple and Multiple Linear Regression models for predicting house prices based on property features.

## Tools Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Dataset
House Price Prediction Dataset  
Target Variable: `price`  
Features Used:
- area
- bedrooms
- bathrooms

## Implementation Steps

1. Imported and explored the dataset using Pandas.
2. Checked for missing values and handled them appropriately.
3. Selected relevant numerical features.
4. Split dataset into training and testing sets (80-20 split).
5. Trained Simple Linear Regression model (area vs price).
6. Trained Multiple Linear Regression model (area, bedrooms, bathrooms).
7. Evaluated model using MAE, MSE, and R² score.
8. Plotted regression line and Actual vs Predicted comparison.

## Model Evaluation Metrics

- **MAE (Mean Absolute Error)** – Measures average prediction error.
- **MSE (Mean Squared Error)** – Penalizes larger errors.
- **R² Score** – Indicates how well the model explains variance in house prices.

## Key Observations

1. House price increases significantly with area.
2. Multiple Linear Regression performs better than Simple Linear Regression.
3. Bedrooms and bathrooms positively influence price.
4. The regression line shows a clear positive correlation between area and price.
5. R² score indicates the model explains a strong portion of price variability.

## Model Interpretation

Regression Equation:

Price = Intercept + (β1 × Area) + (β2 × Bedrooms) + (β3 × Bathrooms)

- Intercept represents base price.
- Coefficients indicate how much price changes with one unit increase in each feature.
- Positive coefficients show direct proportional relationship.

## Conclusion

Linear Regression effectively models the relationship between property features and house price.  
Feature selection and proper preprocessing significantly improve prediction accuracy.

## Future Improvements

- Add Regularization (Ridge / Lasso)
- Perform Cross Validation
- Compare with Random Forest / XGBoost
- Deploy model using Streamlit

---

👨‍💻 Developed by Akash Natarajan
