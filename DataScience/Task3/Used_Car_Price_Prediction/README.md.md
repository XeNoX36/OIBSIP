# Used Car Price Prediction

## Project Overview
This project focuses on predicting the selling prices of used cars using machine learning regression techniques. I explored vehicle listing information, prepared the available features, and compared different regression models to understand how accurately car prices could be estimated.

## Objective
To build a machine learning model that estimates the selling price of a used car based on its age, mileage, brand, fuel type, transmission, and other available vehicle characteristics.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The project uses a publicly available CarDekho used-car dataset.

**Dataset Source:** [CarDekho Vehicle Dataset](https://raw.githubusercontent.com/vinayak-vemula/Car-dekho-Dataset--EDA/main/CAR%20DETAILS%20FROM%20CAR%20DEKHO.csv)

The dataset contains vehicle information including:
- Car Name
- Year
- Selling Price
- Kilometres Driven
- Fuel Type
- Seller Type
- Transmission
- Previous Owners

The selling prices are recorded in Indian Rupees (INR).

## Project Workflow

1. **Data Loading:** Imported the vehicle dataset using Pandas.
2. **Data Inspection:** Examined the dataset structure, data types, missing values, and duplicate records.
3. **Data Cleaning:** Removed duplicate records and standardised categorical values.
4. **Feature Engineering:** Created a car-age feature using the vehicle's manufacturing year and derived an approximate brand field from the car name.
5. **Exploratory Data Analysis:** Examined price distributions and relationships between selling prices and vehicle characteristics.
6. **Data Preprocessing:** Prepared numerical and categorical variables for machine learning.
7. **Data Splitting:** Divided the dataset into training and testing sets.
8. **Model Development:** Trained and compared Linear Regression, Random Forest Regressor, and Gradient Boosting Regressor.
9. **Model Evaluation:** Compared predictions using MAE, RMSE, and R-squared.
10. **Feature Importance:** Examined the features contributing to the predictions.

## How to Run
Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Open `03_Used_Car_Price_Prediction.ipynb` in Jupyter Notebook and run the cells sequentially.

An internet connection is required to download the dataset.

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Key Learning Outcomes
- Data cleaning and preprocessing.
- Feature engineering.
- Handling categorical variables.
- Regression modelling.
- Comparing machine learning algorithms.
- Evaluating prediction errors.
- Understanding feature importance.

## Limitations
The dataset represents used-car listings from India, and prices are in Indian Rupees. The results should not be treated as direct estimates of used-car prices in Nigeria. The brand field is also an approximation derived from the listing name.

## Conclusion
This project provided practical experience in building regression models and evaluating their performance. It demonstrated how vehicle characteristics can be used to estimate selling prices and how model comparison can support the selection of a suitable prediction approach.