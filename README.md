# Logistic Regression on Iris Dataset

This project demonstrates binary classification using logistic regression on the Iris dataset, implemented in a Jupyter notebook ([Logistic-regression.ipynb](Logistic-regression.ipynb)).

## Overview

- Loads the Iris dataset using `scikit-learn`.
- Converts the multiclass target to a binary target: Versicolor (`1`), others (`0`).
- Uses only two features: petal length and petal width.
- Splits the data into training and testing sets.
- Trains a logistic regression model.
- Evaluates the model using accuracy, confusion matrix, and classification report.
- Shows example probability predictions.

## Requirements

- Python 3.12+
- Jupyter Notebook
- pandas
- scikit-learn

Install dependencies with:

```sh
pip install pandas scikit-learn notebook
```

## Usage

1. Open [Logistic-regression.ipynb](Logistic-regression.ipynb) in Jupyter Notebook.
2. Run all cells to execute the workflow.
3. Review the outputs for model performance and predictions.

## Project Structure

- `Logistic-regression.ipynb`: Main notebook containing all code and outputs.

## References

- [scikit-learn LogisticRegression documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [Iris dataset](https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html)