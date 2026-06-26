# Credit Card Fraud Detection using Classification Algorithms

## Overview

This project builds a binary classification system to predict whether a credit card transaction is Fraud or Genuine.

## Problem Statement

Credit card fraud causes major financial losses. The goal is to train classification models that can identify fraudulent transactions from transaction-level features.

## Dataset

- Source: Public credit card fraud dataset from TensorFlow storage
- Local file used in this project: `data/creditcard.csv`
- Target column: `Class` (0 = Genuine, 1 = Fraud)
- The notebook uses a random subset of 120,000 rows (when the file is larger) so results run quickly on standard systems.

## Technologies Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook

## Project Workflow

1. Import libraries
2. Load and inspect dataset
3. Check missing values
4. Perform EDA and basic visualizations
5. Prepare features and target
6. Split data into train and test sets
7. Train Logistic Regression and Decision Tree models
8. Compare model performance using classification metrics
9. Plot confusion matrix for the selected model

## Models Used

- Logistic Regression
- Decision Tree Classifier

## Evaluation Metrics

- Accuracy: Fraction of total predictions that are correct.
- Precision: Out of predicted fraud transactions, how many are actually fraud.
- Recall: Out of actual fraud transactions, how many are correctly identified.
- F1 Score: Harmonic mean of Precision and Recall.

Comparison table (generated from notebook):

| Model | Accuracy | Precision | Recall | F1 Score |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.998708 | 0.806452 | 0.500000 | 0.617284 |
| Decision Tree | 0.999000 | 0.782609 | 0.720000 | 0.750000 |

## Results

Decision Tree was selected as the better-performing model for this run because it achieved higher Recall and F1 Score, which are important for fraud detection.

## Project Structure

```text
credit-card-fraud-detection/
│
├── data/
│   └── creditcard.csv
│
├── Credit_Card_Fraud_Detection.ipynb
├── requirements.txt
└── README.md
```

## Installation

```bash
pip install -r requirements.txt
```

## Usage

1. Open the notebook `Credit_Card_Fraud_Detection.ipynb`.
2. Run all cells in sequence.
3. Review model comparison and confusion matrix output.

## Key Learnings

- Imbalanced datasets require careful metric selection beyond accuracy.
- Precision, Recall, and F1 Score are important for fraud detection.
- Simple classification models can provide useful baseline fraud detection results.
