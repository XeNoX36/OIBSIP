# Iris Flower Classification

## Project Overview
This project focuses on building a machine learning model that can identify the species of an iris flower based on its physical measurements. I explored the dataset, examined the relationships between the features, and compared two classification algorithms to determine which performed better.

## Objective
To develop a classification model capable of predicting whether an iris flower belongs to the Setosa, Versicolor, or Virginica species using its sepal and petal measurements.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The project uses the Iris dataset available directly through Scikit-learn's built-in datasets.

The dataset contains 150 observations across three flower species, with four numerical features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## Project Workflow

1. **Data Loading:** Imported the Iris dataset using Scikit-learn.
2. **Data Exploration:** Examined the dataset structure, feature types, missing values, and descriptive statistics.
3. **Exploratory Data Analysis:** Used pair plots and box plots to understand the distribution of measurements across the three species.
4. **Feature Analysis:** Examined how individual measurements contribute to distinguishing between flower species.
5. **Data Splitting:** Divided the dataset into training and testing sets.
6. **Model Development:** Implemented Logistic Regression and K-Nearest Neighbours (KNN).
7. **Model Evaluation:** Compared model performance using accuracy, classification reports, and confusion matrices.
8. **Model Selection:** Identified the better-performing model based on the test results.

## How to Run
Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Open `01_Iris_Flower_Classification.ipynb` in Jupyter Notebook and run the cells sequentially.

## Evaluation Metrics
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Key Learning Outcomes
- Understanding classification problems.
- Performing exploratory data analysis.
- Preparing datasets for machine learning.
- Comparing classification algorithms.
- Evaluating model performance.

## Conclusion
This project provided practical experience with the machine learning classification workflow, from exploring the dataset to comparing predictive models. It also demonstrated how flower measurements can be used to distinguish between different iris species.