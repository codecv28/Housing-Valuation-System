# Housing Valuation Model

A Machine Learning project that predicts housing prices in California based on features such as location, median income, total rooms, etc. Built using **Python** and **Scikit-Learn**.

## Key Features
* **End-to-End Pipeline:** Automated data processing handling missing values (Imputation), scaling (StandardScaler), and categorical encoding (OneHotEncoder).
* **Model:** Utilizes a **Random Forest Regressor** for robust predictions on non-linear data.
* **Stratified Sampling:** Ensures training/test splits accurately represent the income distribution of the population.
* **Inference Mode:** Automatically detects saved models to switch between *Training* and *Prediction* modes.

### Note
The dataset used in this project is the **California Housing Prices** dataset, sourced from [Kaggle](https://www.kaggle.com/).