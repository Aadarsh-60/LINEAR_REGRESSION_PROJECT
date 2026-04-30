# Regression Project

## Overview
This project demonstrates simple linear regression using a height-weight dataset. It shows how to load data, explore the relationship between weight and height, split data for training and testing, standardize features, train a linear regression model, and evaluate model performance.

## Project Structure
- `DATA/height-weight.csv` - dataset containing `Weight` and `Height` values
- `NoteBooks/3.0-Simple+Linear+Regression.ipynb` - Jupyter notebook with the regression workflow and visualizations

## What the Notebook Covers
- importing required Python libraries
- loading and inspecting the dataset
- plotting the data distribution
- splitting data into train and test sets
- scaling the feature(s)
- training a `LinearRegression` model from `scikit-learn`
- predicting on test data
- calculating error metrics such as MSE, MAE, and RMSE

## Usage
1. Activate the Python virtual environment:
   ```bash
   source .venv/bin/activate
   ```
2. Open the notebook with Jupyter or VS Code:
   ```bash
   code NoteBooks/3.0-Simple+Linear+Regression.ipynb
   ```
3. Run each notebook cell from top to bottom.

## Notes
- The notebook expects the dataset path relative to the notebook location. If the notebook is opened from `NoteBooks/`, the dataset should be loaded from `../DATA/height-weight.csv`.
- Required libraries:
  - pandas
  - matplotlib
  - numpy
  - scikit-learn

## Goal
The goal is to understand the simple linear regression workflow and how weight can be used to predict height using a basic machine learning model.
