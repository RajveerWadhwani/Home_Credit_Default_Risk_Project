# Home Credit Default Risk Prediction

Machine Learning project for predicting customer loan default risk using the Home Credit Default Risk dataset.

---

## Project Overview

The goal of this project is to predict whether a customer will face payment difficulties or default on a loan using customer financial and demographic information.

This project includes:
- Data preprocessing
- Missing value handling
- Feature engineering
- Exploratory Data Analysis (EDA)
- Model training
- Model evaluation
- Visualization

---

## Dataset

Dataset:
[Home Credit Default Risk Dataset](https://www.kaggle.com/competitions/home-credit-default-risk?utm_source=chatgpt.com)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning Models

The following classification models were trained and compared:

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

---

## Data Preprocessing

The following preprocessing steps were performed:
- Handling missing values
- Label Encoding categorical features
- Feature scaling
- Removing constant columns
- Correlation analysis
- Feature selection

---

## Exploratory Data Analysis

EDA techniques used:
- Loan default distribution
- Missing value analysis
- Correlation analysis
- Income distribution
- Credit amount visualization
- Feature importance plots
- Confusion matrix
- ROC curve

---

## Evaluation Metrics

Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

Since the dataset is imbalanced, Recall and ROC-AUC were considered important metrics.

---

## Results

| Model | Accuracy |
|---|---|
| Logistic Regression | 0.91 |
| Random Forest | 0.92 |
| Gradient Boosting | 0.91 |
| Neive Bayes | 0.91 |

Best Performing Model:
```text
Random Forest Classifier
```

---

## Visualizations

The project includes:
- Correlation heatmaps
- Target distribution plots
- Feature importance plots
- Confusion matrix
- ROC curve

---

## Project Structure

```text
Home-Credit-Default-Risk/
│
├── data/
├── notebooks/
├── README.md
├── requirements.txt
└── home_credit_default_prediction.ipynb
```

---

## Installation

Clone repository:

```bash
git clone YOUR_REPOSITORY_LINK
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Run Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run:
```text
Home credit default prediction.ipynb
```

---

## Conclusion

This project demonstrates how machine learning techniques can be used to predict loan default risk using real-world financial data.

The project highlights the importance of preprocessing, feature engineering, handling imbalanced datasets, and proper evaluation metrics in credit risk prediction systems.

---

## Author

Rajveer Wadhwani