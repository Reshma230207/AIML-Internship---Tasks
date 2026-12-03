# Titanic Data Cleaning and Visualization with Pandas

## Dataset
Titanic passenger data (891 rows, 12 columns).
Source: https://www.kaggle.com/datasets/yasserh/titanic-dataset

## Steps
1. Loaded and inspected the data with Pandas
2. Removed duplicate rows and checked for duplicate PassengerIds
3. Handled missing values: Cabin dropped (with a HasCabin flag), Age median-imputed, Embarked mode-imputed
4. Fixed incorrect data: standardized text fields and converted Pclass and Survived to correct types
5. Created distribution and survival plots by sex and passenger class

## Key Findings
- Female passengers survived at a much higher rate than males.
- First-class passengers survived more often than third-class passengers.

## Files
- `titanic_data_cleaning.ipynb`: the Colab notebook with code, outputs, and plots
- `images/`: exported plots (optional)

## How to Run
Open the notebook in Google Colab, upload the Kaggle zip file, and run all cells.
