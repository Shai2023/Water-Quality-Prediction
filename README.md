# Water Quality Prediction

A machine-learning project that evaluates water potability using physicochemical water-quality measurements.

## Project Overview

The project uses a public water-potability dataset containing **3,276 records** and **9 features**. It explores the data, prepares it for modeling, and compares two classification approaches to predict whether a water sample is suitable for drinking.

## Workflow

1. Explored and analyzed the dataset.
2. Prepared the features for machine-learning models.
3. Trained and evaluated a Neural Network and a Support Vector Machine (SVM).
4. Compared model performance using classification metrics.

## Models & Results

| Model | Test Accuracy |
|---|---:|
| Neural Network | 66.25% |
| Support Vector Machine (SVM) | 67.00% |

The results show that both models provide a baseline for water-potability classification, with SVM performing slightly better on the reported test evaluation.

## Tools & Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib and Seaborn
- Neural Networks
- Support Vector Machines (SVM)

## Dataset

The project uses a public water-potability dataset sourced from Kaggle. The target variable indicates whether a water sample is potable.

## Notes

This is an educational machine-learning project. The reported accuracy reflects the evaluation conducted for this project and should not be interpreted as a deployment-ready water-safety assessment. Real drinking-water decisions require validated laboratory testing and appropriately validated models.
