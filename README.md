# machine-learning-journey
# Linear Regression From Scratch

## Overview

This project implements a Linear Regression model from scratch using Python and NumPy to predict real-estate prices based on six input features.

The main objective is to understand how Linear Regression works internally, including prediction, cost calculation, gradient computation, and Batch Gradient Descent.

## Dataset

This project uses the [Real Estate Valuation dataset](https://archive.ics.uci.edu/dataset/477/real+estate+valuation) from the UCI Machine Learning Repository.

- Number of examples: 414
- Input features: 6
- Target: House price of unit area

The dataset is not included in this repository. Download it from the original source.

**Attribution:** I-Cheng Yeh, Real Estate Valuation dataset, UCI Machine Learning Repository.

**License:** CC BY 4.0.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Feature and target preparation
3. Train/test splitting
4. Feature scaling using Z-score standardization
5. Model initialization
6. Prediction implementation
7. Cost function implementation
8. Gradient computation
9. Batch Gradient Descent
10. Model evaluation using MAE, MSE, and RMSE
11. Actual vs. predicted visualization

## Model Evaluation

The model was evaluated using 331 training examples and 83 testing examples.

| Metric | Training | Testing |
|---|---:|---:|
| MAE | 5.94 | 6.93 |
| MSE | 62.27 | 138.65 |
| RMSE | 7.89 | 11.78 |

The model produced reasonably close predictions for many examples, although some predictions had substantial errors, particularly for higher-priced properties.

## How to Run

1. Download the dataset from the UCI source linked above.
2. Open the notebook in Google Colab.
3. Upload the downloaded dataset to your Google Drive dataset folder.
4. Run the notebook cells in order.

## Learning Outcomes

Through this project, I practiced implementing the internal mechanics of Linear Regression, working with NumPy arrays, preparing data, applying gradient descent, and evaluating model performance.

This is part of my ongoing journey in machine learning and practical engineering.
