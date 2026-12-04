# Titanic Survival Prediction — Classification Model Comparison

## Project Overview

This project focuses on predicting whether a passenger survived the Titanic disaster using Machine Learning classification algorithms.

I explored the Titanic dataset, performed data cleaning and preprocessing, created visualisations, and implemented four different classification algorithms.

The main goal was to compare their performance and understand how different Machine Learning algorithms approach the same classification problem.

## Dataset

The dataset contains 891 passenger records and 12 original columns.

It includes information such as:
- Passenger class
- Gender
- Age
- Number of siblings and spouses
- Number of parents and children
- Ticket fare
- Port of embarkation
- Survival status

**Target Variable:**
- `0` — Did not survive
- `1` — Survived

Dataset source: [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data)

## Project Workflow

The project was completed through the following steps:

1. **Data Loading:** Loaded the Titanic dataset using Pandas.
2. **Data Exploration:** Examined the dataset structure, columns, data types, and statistical information.
3. **Missing Value Analysis:** Identified missing values using Pandas and visualised them using Seaborn.
4. **Data Cleaning:** Handled missing Age values and removed selected unnecessary columns.
5. **Exploratory Data Analysis (EDA):** Created visualisations using Matplotlib and Seaborn to understand passenger characteristics and survival patterns.
6. **Categorical Encoding:** Converted categorical features into numerical dummy variables.
7. **Feature and Target Separation:** Separated the input features (X) and target variable (y).
8. **Train-Test Split:** Divided the dataset into training and testing sets.
9. **Model Training:** Implemented four classification algorithms using Scikit-learn.
10. **Cross-Validation:** Used five-fold cross-validation to evaluate model performance.
11. **Model Evaluation:** Evaluated predictions using classification reports and confusion matrices.
12. **Model Comparison:** Compared the performance of all four classification algorithms using different 

## Machine Learning Algorithms

I implemented the following classification algorithms:

### 1. Logistic Regression
Used as the initial classification model to predict passenger survival.

### 2. K-Nearest Neighbors (KNN)
Experimented with different neighbour values (K = 3, 5, 7, 9, 11) and selected K = 9 based on the highest observed cross-validation accuracy.

### 3. Decision Tree Classifier
Implemented a tree-based classification model to predict survival using feature-based splitting.

### 4. Random Forest Classifier
Implemented an ensemble learning algorithm using 200 decision trees and combined their predictions for classification.

## Model Performance Comparison

The following table summarises the recorded experimental results:

| Algorithm | Cross-Validation Accuracy | Test Accuracy |
|---|---:|---:|
| Logistic Regression | 80.91% | 78.00% |
| KNN (K=9) | 82.34% | 77.61% |
| Decision Tree | 75.61% | 78.73% |
| Random Forest | 79.46% | 79.48% |

**Observations:**

- KNN achieved the highest average cross-validation accuracy of 82.34%.
- Random Forest achieved the highest recorded test accuracy of 79.48%.
- Decision Tree achieved 78.73% test accuracy.
- Logistic Regression achieved approximately 78% test accuracy in its original evaluation.

Random Forest performed best according to test accuracy in these experiments, while KNN achieved the highest cross-validation average.

**Evaluation note:** The Logistic Regression test result came from the original unscaled model, whereas its cross-validation result came from a StandardScaler pipeline. Therefore, these results should be treated as recorded experimental results rather than a fully controlled comparison.

## Model Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Five-fold Cross-validation

These metrics helped evaluate overall performance and understand the classification errors made by each model.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
titanic-survival-prediction/
│
├── Dataset/
│   └── titanic_train.csv
│
├── notebooks/
│   └── titanic_survival_prediction.ipynb
│
└── README.md
```

## Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing
- Handling missing values
- Exploratory Data Analysis
- Categorical feature encoding
- Implementing classification algorithms
- Feature scaling and pipelines
- Hyperparameter experimentation
- Cross-validation
- Evaluating and comparing Machine Learning models

## Conclusion

This project helped me understand how multiple classification algorithms can be applied to the same dataset and how their performance can differ.

It strengthened my practical understanding of the Scikit-learn workflow, from preparing raw data to training models and evaluating their predictions.

This is part of my ongoing journey of learning Machine Learning through practical implementation and project development.
