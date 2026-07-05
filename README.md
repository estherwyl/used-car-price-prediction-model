# Used Car Price Prediction Tool

An end-to-end machine learning project to predict used car prices in Malaysia and support more accurate procurement decisions for online used-car marketplaces.

## Overview

This project explores how machine learning can improve the speed, consistency, and accuracy of used-car price quotation in a real marketplace context. The goal is to help online used-car platforms reduce pricing error, improve operational efficiency, and lower inventory risk when buying in cars.

## Problem Statement

Traditional used-car pricing often relies on manual valuation and subjective judgment. This creates three business problems:

- information asymmetry, which reduces trust and pricing fairness
- slow quotation processes, which hurt conversion and operational efficiency
- weak pricing accuracy, which increases inventory risk and reduces gross profit

## Dataset

This project uses 45,622 used-car records from the Malaysian market covering a one-year period.

Features considered include:

- vehicle specifications
- features and options
- ownership and seller type
- condition and inspection score
- mileage
- location

Dataset not included due to data confidentiality. This repository contains project artifacts, methodology, and results only.

## Approach

Built in Python using Jupyter Notebook, this project followed an end-to-end machine learning workflow:

- data cleaning and preprocessing
- exploratory data analysis
- feature engineering
- model comparison across multiple regression approaches
- evaluation using RMSE, MAPE, and MAE

Models explored included:

- Linear Regression
- CART
- Random Forest
- Gradient Boosting Machine
- XGBoost
- CatBoost

After iterative feature engineering and model evaluation, Random Forest was selected as the best-performing model.

## Results

Final model performance:

RMSE: 1777
MAPE: 1.78%

These results indicate that the model can support more accurate and scalable used-car valuation in a marketplace setting.

## Business Value

This project was designed with business usability in mind, not just model accuracy.

Potential value includes:

- faster quotation turnaround
- reduced manual effort in valuation
- lower pricing error and inventory risk
- stronger gross profit through better buy-in pricing decisions
- a scalable decision-support tool that can improve over time with more data

## Files

- price_model.ipynb — main notebook
- handle residual.ipynb
- EDA.ipynb
- poster.pdf — summary poster of the project
- report.pdf — full written report

## What This Project Demonstrates

- hands-on machine learning model development
- feature engineering and model evaluation
- translating business problems into data science workflows
- designing AI/ML solutions for real-world decision support

## Notes

This was originally completed as a capstone project in the NUS Master of Science in Business Analytics program.
