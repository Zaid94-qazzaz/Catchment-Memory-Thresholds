This repository contains the code developed for the study:

"Understanding Catchment Memory Effects on Flood Generation Using Threshold Analysis and Explainable Machine Learning"

Overview

The project investigates the influence of antecedent rainfall (catchment memory) on flood occurrence using data from selected CAMELS catchments. The workflow integrates:

Rainfall-memory feature extraction (RainLag1, Rain7, Rain14)
Correlation and threshold analysis
Flood occurrence classification using XGBoost
Model interpretation using SHAP (SHapley Additive exPlanations)
Catchment-scale comparison of flood-generation mechanisms
Data

The analysis uses hydro-meteorological data from the CAMELS (Catchment Attributes and Meteorology for Large-Sample Studies) dataset.

Main Components
Data preprocessing and feature engineering
Rainfall-memory indicator generation
Threshold-based flood analysis
XGBoost model training and evaluation
SHAP feature importance and dependence analysis
Visualization of results
Requirements
Python 3.x
pandas
numpy
scikit-learn
xgboost
shap
matplotlib
seaborn
Citation

If you use this code, please cite the associated publication when available.

License

This repository is provided for research and educational purposes.
