# Sales Prediction from Advertising Spend

## Project Overview
This project examines the relationship between advertising expenditure and sales using machine learning regression techniques. I explored how spending across TV, radio, and newspaper advertising channels relates to sales and compared different models to estimate sales performance.

## Objective
To build a regression model that predicts sales based on advertising expenditure and examine which advertising channels have stronger relationships with sales in the dataset.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The project uses the classic ISLR Advertising dataset.

**Dataset Source:** [ISLR Data – Advertising Dataset](https://trevorhastie.github.io/ISLR/data.html)

The dataset contains 200 observations and includes:
- TV Advertising Spend
- Radio Advertising Spend
- Newspaper Advertising Spend
- Sales

The advertising budgets and sales values are expressed in thousands, as described in the source material.

## Project Workflow

1. **Data Loading:** Imported the Advertising dataset using Pandas.
2. **Data Inspection:** Examined the dataset structure, data types, missing values, and descriptive statistics.
3. **Exploratory Data Analysis:** Used pair plots and scatter plots to examine relationships between advertising expenditure and sales.
4. **Correlation Analysis:** Created a correlation heatmap to examine the relationships among the advertising channels and sales.
5. **Data Splitting:** Divided the dataset into training and testing sets.
6. **Model Development:** Implemented Linear Regression as a baseline model and Random Forest Regressor for comparison.
7. **Model Evaluation:** Compared model performance using MAE, RMSE, and R-squared.
8. **Residual Analysis:** Examined prediction errors to understand how closely the models estimated actual sales.
9. **Feature Importance:** Compared model coefficients and feature importance to understand the contribution of each advertising channel.

## How to Run
Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Open `05_Advertising_Sales_Prediction.ipynb` in Jupyter Notebook and run the cells sequentially.

An internet connection is required to download the dataset.

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Key Learning Outcomes
- Exploratory data analysis.
- Correlation analysis.
- Regression modelling.
- Model comparison.
- Residual analysis.
- Feature importance interpretation.
- Communicating findings through visualisation.

## Limitations
The dataset is a historical teaching dataset containing only 200 observations. The relationships identified should not be interpreted as proof that increasing advertising expenditure will directly cause a particular change in sales.

## Conclusion
This project demonstrates how regression techniques can be used to examine advertising expenditure and estimate sales. It also provides practical experience in comparing models, evaluating prediction errors, and interpreting the relationships between business variables.