# NYC Taxi Tip Prediction – Machine Learning Model Outcomes

## Project Overview

The New York City Taxi & Limousine Commission (NYC TLC) partnered with Automatidata to develop a machine learning model that predicts whether a taxi passenger will be a **generous tipper**.

Initially, the objective was to predict **non-tippers**, but the approach was reconsidered due to ethical concerns. Instead, the project focused on identifying **generous tippers**, defined as riders who tip **20% or more of the total fare**.

The purpose of the model is to help generate insights that may assist taxi drivers in understanding tipping behavior and identifying patterns that influence tip amounts.

---

## Business Problem

Taxi drivers rely heavily on tips as a source of income. However, tipping behavior varies widely among passengers.

The key business question addressed in this project is:

**Can machine learning be used to predict whether a rider will be a generous tipper?**

By answering this question, the NYC TLC hopes to better understand tipping patterns and potentially improve driver revenue strategies.

---

## Project Objective

The objectives of this project are to:

- Build machine learning models to predict **generous tipping behavior**
- Compare different modeling approaches
- Evaluate predictive performance using classification metrics
- Identify insights from the model results
- Recommend improvements for future modeling efforts

---

## Data Assumptions

The data team hypothesized that certain features might influence tipping behavior, including:

- Trip itinerary
- Predicted fare amount
- Time of day
- Trip characteristics

The expectation was that these factors could reveal patterns associated with higher tipping behavior.

---

## Machine Learning Models Used

Two machine learning algorithms were implemented and evaluated:

### Random Forest Classifier
An ensemble learning method that builds multiple decision trees and combines their predictions to improve classification performance.

### XGBoost Classifier
A gradient boosting algorithm designed for high-performance predictive modeling.

These models were trained to classify whether a rider would be a **generous tipper (≥20%) or not**.

---

## Model Performance

After training and evaluation, the models produced relatively weak predictive performance.

### Key Result

| Metric | Value |
|------|------|
| F1 Score | 0.350 |

The low F1 score indicates that the relationship between the available features and tipping behavior is **not strong enough to produce reliable predictions**.

---

## Key Findings

Several important insights emerged from the analysis:

- Trip characteristics alone are **not strong predictors of tipping behavior**.
- There is **weak correlation between trip variables and tip percentage**.
- The models show limited ability to accurately identify generous tippers.

Because of these limitations, the model should be used **only as an exploratory tool rather than a decision-making system**.

---

## Business Implications

Although the model does not provide highly accurate predictions, it can still offer value by:

- Helping identify potential patterns in tipping behavior
- Providing exploratory insights for future analysis
- Supporting further research into factors affecting tips

However, predictions should be interpreted with **high uncertainty**.

---

## Recommendations for Future Improvement

To improve model performance, the following enhancements are recommended:

### 1. Collect More Detailed Data
Adding **driver-level and passenger-level data** could improve prediction accuracy, such as:

- Historical tipping behavior
- Driver experience
- Passenger demographics
- Trip history

### 2. Perform Clustering Analysis
Using **K-Means clustering** could help identify natural groups of riders and trips that share similar tipping patterns.

### 3. Feature Engineering
Developing additional features from the dataset could reveal hidden relationships affecting tipping behavior.

---

## Next Steps

The Automatidata team recommends:

- Presenting the current findings to the NYC Taxi & Limousine Commission
- Explaining the **limitations of the current model**
- Using the model cautiously as a **rough indicator rather than a reliable predictor**
- Expanding the dataset with additional behavioral and contextual features

Additional data collection and analysis will be required before building a reliable production-level tipping prediction model.

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Machine Learning Techniques

- Classification Modeling
- Random Forest
- XGBoost
- Model Evaluation (F1 Score)
- Feature Analysis
- Exploratory Machine Learning

---

## Conclusion

The machine learning models developed in this project provided limited predictive accuracy in identifying generous tippers.

Although the models do not currently provide strong predictive power, they offer useful insights into the complexity of tipping behavior and highlight the need for richer datasets and advanced feature engineering.

Future work involving **additional data sources and clustering analysis** may significantly improve model performance.

---

## Author

This project was developed as part of a **data analytics and machine learning study using New York City Taxi & Limousine Commission trip data.**
