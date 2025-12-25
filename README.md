 #  Weather Temperature Forecasting  
### Predicting Mean Daily Temperature Using Machine Learning

---

##  Overview

This project focuses on forecasting **daily mean temperature** using historical weather data.  
Two machine learning models were developed and compared:

- **Linear Regression**  
- **XGBoost Regressor**

The goal is to evaluate how well each model can predict future temperature values based on weather features such as humidity, wind speed, pressure, and date-based features.

---

##  Project Objectives

- Prepare and preprocess historical weather data  
- Engineer meaningful time-based features (month, day of week, day of year)  
- Scale numerical features for better model performance  
- Train and evaluate multiple machine learning models  
- Visualize predictions vs. actual temperature values  
- Compare models using standard regression metrics (MAE, RMSE, R²)

---

##  Models Performance

| Model              | RMSE    | MAE     | R² Score |
|--------------------|---------|---------|----------|
| Linear Regression  | 0.4141  | 0.3170  | 0.7692   |
| XGBoost            | 0.4007  | 0.3244  | 0.7839   |

- **XGBoost achieved the best performance**, slightly outperforming Linear Regression.  
- Both models show **strong predictive ability**, with XGBoost capturing non-linear patterns more effectively.

---


##  Project Structure

│
├── data/
│   └── weather.csv
├── notebooks/
│   └── model_training.ipynb
├── src/
│   ├── preprocessing.py
│   ├── modeling.py
│   └── visualization.py
└── README.md


---

## Conclusion

- This project demonstrates how traditional machine learning models can effectively forecast weather-related time series data.
- XGBoost proved to be the most accurate model, offering robust performance and improved predictive power.

