# Unemployment Analysis in India

## Project Overview
This project explores unemployment trends across different regions of India using Python. I examined changes in unemployment rates over time, compared regional patterns, and investigated how the available data differed before and after the beginning of the COVID-19 period.

## Objective
To analyse unemployment patterns across Indian regions, identify areas with higher recorded unemployment rates, and understand how unemployment changed over the period covered by the dataset.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
The project uses the publicly available *Unemployment in India* dataset.

**Dataset Source:** [Unemployment in India – CSV](https://raw.githubusercontent.com/deepanshudagdi/Unemployment-in-India/main/Unemployment%20in%20India.csv)

The dataset contains information such as:
- Region
- Date
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)

The referenced dataset covers May 2019 to June 2020.

## Project Workflow

1. **Data Loading:** Imported the unemployment dataset using Pandas.
2. **Data Inspection:** Examined the dataset structure, column names, data types, and missing values.
3. **Data Cleaning:** Standardised column names, converted date fields, and handled missing records.
4. **Regional Analysis:** Compared unemployment rates across different regions.
5. **Time-Series Analysis:** Examined monthly unemployment patterns.
6. **Regional Visualisation:** Created line charts to compare unemployment trends across selected regions.
7. **Top 10 Analysis:** Identified regions with the highest average unemployment rates in the available records.
8. **Correlation Analysis:** Used a heatmap to examine relationships between numerical variables.
9. **COVID-19 Comparison:** Compared the available observations before and after the start of the COVID-19 period.

## How to Run
Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Open `02_Unemployment_Analysis_India.ipynb` in Jupyter Notebook and run the cells sequentially.

An internet connection is required to download the dataset.

## Key Learning Outcomes
- Data cleaning and preparation.
- Working with date and time variables.
- Exploratory data analysis.
- Regional and time-series analysis.
- Data visualisation using Matplotlib and Seaborn.
- Interpreting trends and correlations.

## Limitations
The dataset covers a relatively short period. The comparison around COVID-19 is descriptive and does not establish that the pandemic caused any observed change in unemployment.

## Conclusion
This project demonstrates how data analysis can be used to examine unemployment patterns, compare regional differences, and communicate economic trends through visualisations. It also highlights the importance of considering data coverage and limitations when interpreting findings.