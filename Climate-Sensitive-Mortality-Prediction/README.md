# Climate-Sensitive Mortality Prediction

## Project Overview

This project focuses on analysing mortality records and using machine learning to predict whether a recorded death is classified as climate-sensitive or not.

The project uses demographic, geographical, and climate-related information to train and evaluate classification models.

## Project Objective

The main objective is to build a machine learning model that can predict the climate-sensitive classification of mortality records based on the information provided in the dataset.

## Dataset

The dataset contains information such as:

- Age and gender
- Geographic location and coordinates
- Average, minimum, and maximum temperature
- Precipitation
- Climate-sensitive mortality classification (target variable)

The target variable is `is_climate_sensitive`:

- `0` – Not climate-sensitive
- `1` – Climate-sensitive

## Project Process

The project involved the following steps:

1. **Data Understanding:** Examining the dataset and its variables.
2. **Data Cleaning:** Checking for missing values, duplicates, incorrect data types, and inconsistencies.
3. **Exploratory Data Analysis:** Studying patterns and relationships in the data.
4. **Feature Preparation:** Selecting relevant variables and preparing them for modelling.
5. **Model Development:** Training Logistic Regression and Random Forest models.
6. **Model Evaluation:** Comparing performance using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.
7. **Prediction:** Generating predictions for the supplied test dataset.

## Models Used

- Logistic Regression
- Random Forest Classifier
- Dummy Classifier (baseline comparison)

## Model Evaluation

The models were evaluated using a location-based validation split. Records from the same named location were kept together to assess performance on locations not seen during training.

Logistic Regression achieved slightly higher accuracy, while Random Forest provided a more balanced performance across the two classes.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- GitHub

## Project Limitations

The dataset does not explain exactly how the climate-sensitive labels were assigned. Therefore, the model predicts classifications already provided in the dataset; it does not establish that climate directly caused a particular death.

The test dataset also contains locations that are largely different from those in the training data. This makes generalisation to new locations an important consideration.

## Conclusion

This project demonstrates how machine learning can be applied to mortality data to identify patterns and predict climate-sensitive classifications. It also highlights the importance of data preparation, model evaluation, and understanding dataset limitations.
