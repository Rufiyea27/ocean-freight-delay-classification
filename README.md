# Ocean Freight Carrier Delay Classification

## Project Overview

This project predicts whether an ocean freight vessel will arrive more than **24 hours late** at its destination port using machine learning classification models.

The objective is to help logistics and supply chain teams proactively identify high-risk voyages and improve operational planning.

---

## Business Problem

Ocean freight schedule reliability is often between **50–60%**, making delays a major challenge for global supply chains.

This project builds a predictive model that classifies voyages into:

* **0** → On Time / Acceptable Delay (≤ 24 hours)
* **1** → Delayed (> 24 hours)

---

## Dataset

A synthetic dataset containing **5,000 voyage records** was generated using Python.

Features include:

* Carrier Code
* Origin Port
* Destination Port
* Scheduled Transit Days
* Departure Delay Hours
* Vessel Capacity (TEU)
* Season Quarter

Additional engineered features:

* Departure Risk Bin
* Port Route

---

## Project Workflow

1. Problem Definition
2. Synthetic Data Generation
3. Data Auditing
4. Exploratory Data Analysis
5. Feature Engineering
6. Data Preparation
7. Logistic Regression Model
8. Decision Tree Model
9. Model Evaluation
10. Model Deployment Preparation

---

## Machine Learning Models

* Logistic Regression
* Decision Tree Classifier

---

## Model Performance

| Model               | Accuracy | Precision | Recall | F1 Score |
| ------------------- | -------: | --------: | -----: | -------: |
| Logistic Regression |    87.6% |     88.3% |  89.3% |    88.8% |
| Decision Tree       |    82.5% |     83.8% |  84.6% |    84.2% |

The Logistic Regression model was selected as the final model because it achieved the highest Recall, which aligns with the business objective of minimizing missed delay predictions.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Jupyter Notebook

---

## Future Improvements

* Random Forest
* XGBoost
* Hyperparameter Tuning
* Cross Validation
* Streamlit Deployment
* Docker Containerization

---

## Author

Built as an end-to-end Machine Learning portfolio project.
# ocean-freight-delay-classification
