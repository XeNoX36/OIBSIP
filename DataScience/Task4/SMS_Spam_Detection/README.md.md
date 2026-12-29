# SMS Spam Detection with Machine Learning

## Project Overview
This project focuses on identifying spam messages using machine learning and natural language processing techniques. I worked with labelled SMS messages, prepared the text data, converted messages into numerical features using TF-IDF, and compared two classification algorithms.

## Objective
To develop a machine learning model that can distinguish between spam and legitimate messages based on their text content.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Natural Language Processing (NLP)
- Jupyter Notebook

## Dataset
The project uses the **UCI SMS Spam Collection** dataset.

**Dataset Source:** [UCI Machine Learning Repository – SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

The dataset contains labelled SMS messages classified into two categories:
- Ham: Legitimate messages.
- Spam: Unwanted or fraudulent messages.

The original collection contains 5,574 labelled messages before duplicate removal.

## Project Workflow

1. **Data Loading:** Downloaded and imported the SMS Spam Collection dataset.
2. **Data Inspection:** Examined the dataset structure, message labels, and class distribution.
3. **Data Cleaning:** Removed duplicate messages and prepared the text data.
4. **Text Vectorisation:** Applied TF-IDF (Term Frequency–Inverse Document Frequency) to convert message text into numerical features.
5. **Data Splitting:** Divided the dataset into training and testing sets.
6. **Model Development:** Implemented Multinomial Naive Bayes and Logistic Regression.
7. **Model Evaluation:** Compared the models using accuracy, precision, recall, F1-score, and confusion matrices.
8. **Performance Interpretation:** Examined spam recall to understand how effectively each model identifies actual spam messages.

## How to Run
Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Open `04_SMS_Spam_Detection.ipynb` in Jupyter Notebook and run the cells sequentially.

An internet connection is required to download the dataset.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Why Recall Matters
Recall is particularly important in spam detection because it measures the proportion of actual spam messages correctly identified by the model.

A model with low spam recall may allow many unwanted messages to pass through as legitimate messages. However, recall should also be considered alongside precision to avoid incorrectly classifying legitimate messages as spam.

## Key Learning Outcomes
- Text preprocessing.
- Introduction to Natural Language Processing.
- TF-IDF feature extraction.
- Text classification.
- Comparing machine learning algorithms.
- Evaluating classification performance.

## Dataset Note
Although the assignment describes email spam detection, the dataset used in this project contains SMS messages. The project is therefore presented accurately as SMS Spam Detection.

## Conclusion
This project demonstrates how machine learning and text-processing techniques can be applied to message classification. It also highlights the importance of choosing suitable evaluation metrics when dealing with imbalanced classification problems.