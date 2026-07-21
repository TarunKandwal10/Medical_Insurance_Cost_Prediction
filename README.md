# Medical Insurance Cost Prediction using Multiple Linear Regression

## Project Overview
This project uses Multiple Linear Regression to predict medical insurance costs based on individual health factors like age, gender, BMI, number of children, smoking habits, and location.

## Dataset
The dataset `insurance.csv` contains 1,338 customer records with the following columns:
- `age`: Age of primary beneficiary
- `sex`: Gender (female, male)
- `bmi`: Body Mass Index
- `children`: Number of children/dependents covered
- `smoker`: Smoking status (yes, no)
- `region`: Residential region in the US
- `charges`: Individual medical costs billed by health insurance

## Libraries Required
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Steps Performed
1. Load dataset and perform basic exploratory data analysis.
2. Check for missing values and summary statistics.
3. Encode categorical columns using `LabelEncoder`.
4. Split dataset into 80% training data and 20% testing data.
5. Train a `LinearRegression` model using scikit-learn.
6. Evaluate model using MAE, MSE, RMSE, and R2 score.
7. Visualize actual vs predicted charges.

## Results
- **MAE**: ~4186.50
- **MSE**: ~33596915.80
- **RMSE**: ~5796.28
- **R2 Score**: ~0.7836

## How to Run
Run `Assignment-1.ipynb` in Jupyter Notebook.