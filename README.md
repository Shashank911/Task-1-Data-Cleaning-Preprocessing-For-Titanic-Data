# Task 1: Data Cleaning & Preprocessing For Titanic Data

## Objective
Clean and preprocess the Titanic dataset for ML modeling.

## Steps Performed
- Loaded and explored the dataset
- Handled missing values in `Age` (median) and `Embarked` (mode)
- Dropped `Cabin` due to excessive missing values
- Encoded categorical features (`Sex` label encoding, `Embarked` one-hot)
- Standardized numerical features (`Age` and `Fare`)
- Visualized and removed outliers in `Fare` using boxplots and IQR

## Files Included
- titanic_preprocessing.ipynb
- titanic.csv
- Readme.md

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn (StandardScaler)
