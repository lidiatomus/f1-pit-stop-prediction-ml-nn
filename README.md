# F1 Pit Stop Prediction – Machine Learning and Neural Networks

This repository contains two machine learning assignments focused on predicting Formula 1 pit stop decisions using lap-level race strategy data.

The goal is to predict whether a driver will make a pit stop in the next lap using the target variable `PitNextLap`.

## Dataset

Dataset: F1 Strategy Dataset | Pit Stop Prediction  
Source: Kaggle

Each row represents one lap completed by one driver. The dataset includes features related to race progress, tire life, tire degradation, lap time changes, driver position, and pit stop events.

Target variable:

- `0` → the driver will not pit in the next lap
- `1` → the driver will pit in the next lap

## Assignment 1 – Classical Machine Learning Models

The first notebook implements and compares classical machine learning models using scikit-learn.

Models used:

- Decision Tree
- Support Vector Machine
- Random Forest

Main steps:

- dataset description and exploration
- preprocessing, encoding, and scaling
- train/test split with stratification
- class imbalance handling using SMOTE
- model training and evaluation
- GridSearchCV optimization
- feature selection
- feature engineering
- final model comparison

Best model: **Random Forest**

## Assignment 2 – Neural Network Models

The second notebook implements Neural Network-based models using TensorFlow/Keras.

Models used:

- Baseline Neural Network
- Optimized Neural Network
- Neural Network with selected features
- Neural Network with engineered features

Main steps:

- dataset description and exploration
- preprocessing, encoding, and scaling
- train/test split with stratification
- class imbalance handling using SMOTE
- evaluation function with metrics and confusion matrix
- neural network training function
- loss and accuracy curve analysis
- feature selection
- feature engineering
- comparison with Assignment 1

Best neural model: **Baseline Neural Network**

## Results Summary

The Random Forest model from Assignment 1 achieved better performance than the Neural Network models from Assignment 2.

This suggests that ensemble tree-based methods are better suited for this structured tabular dataset, while Neural Networks still achieved good recall for detecting pit stop events.

## Technologies Used

- Python
- pandas
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- TensorFlow / Keras
- Google Colab / Jupyter Notebook

## How to Run

Place the dataset file in the same directory as the notebooks:

```text
f1_strategy_dataset_v4.csv

Then run the notebooks from top to bottom.

Required packages:

pip install pandas matplotlib seaborn scikit-learn imbalanced-learn tensorflow
Repository Structure
.
├── TomusLidia.ipynb        # Assignment 1 – Classical ML models
├── TomusLidiaA2.ipynb      # Assignment 2 – Neural Network models
├── f1_strategy_dataset_v4.csv
└── README.md
