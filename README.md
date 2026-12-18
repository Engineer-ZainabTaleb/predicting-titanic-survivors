# Titanic Survival Prediction

## Project Overview

This project applies supervised machine learning to predict passenger survival on the Titanic using features such as age, sex, passenger class, and fare.

The project covers the complete machine learning workflow, from exploratory data analysis and preprocessing to model training, evaluation, and prediction.

## Project Objectives

- Explore and understand the Titanic dataset.
- Analyze missing values and feature distributions.
- Clean and preprocess the data.
- Perform feature engineering to improve model performance.
- Train and compare classification models.
- Evaluate model performance using multiple metrics.
- Generate survival predictions for the test dataset.

## Dataset

The dataset is from the [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data).

The target variable is `Survived`:

- `0`: Did not survive.
- `1`: Survived.

## Technologies and Libraries

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook
- Git and GitHub

## Project Workflow

1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Feature engineering
5. Model training
6. Model evaluation and comparison
7. Final predictions
8. Results analysis and conclusions

## Models and Evaluation

The project uses classification models to predict passenger survival.

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Results

The Random Forest model achieved the following results on the evaluation set:

| Metric | Result |
|---|---:|
| Accuracy | 81.01% |
| F1-score | 74.24% |

These results provide a baseline for evaluating the model's ability to predict passenger survival.

## Project Structure

```text
Titanic-Survival-Prediction/
├── data/
│   ├── train.csv
│   └── test.csv
├── notebooks/
│   └── titanic_analysis.ipynb
├── outputs/
├── README.md
├── .gitignore
└── requirements.txt
```

## Key Learning Outcomes

- Applying supervised machine learning to a real-world dataset.
- Performing exploratory data analysis and data preprocessing.
- Engineering features for classification tasks.
- Training and evaluating machine learning models.
- Interpreting classification metrics and model performance.

## Author

**Zainab Taleb**
