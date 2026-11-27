# Predicting Machine Failures Using Machine Learning

## Project Overview

This project was developed as part of the CSC1181/CSC1203 Machine Learning module at Dublin City University (DCU). It aims to classify machine failures using industrial operating data and evaluate the effectiveness of machine learning models in supporting predictive maintenance.

## Dataset

The project uses the AI4I 2020 Predictive Maintenance Dataset, containing 10,000 synthetic industrial observations.

Six input features were selected:

- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear
- Product type

**Target variable:** Machine failure (0 = No Failure, 1 = Failure).

Dataset source: https://archive.ics.uci.edu/dataset/601/ai4i

## Methodology

- Data cleaning and exploratory data analysis (EDA).
- Feature engineering and selection.
- Data preprocessing and an 80:20 stratified train-test split.
- Model training and five-fold stratified cross-validation.
- Hyperparameter tuning using GridSearchCV.
- Model evaluation, interpretation and error analysis.

## Machine Learning Models

- **Dummy Classifier:** Baseline model.
- **Logistic Regression:** Interpretable binary classification model.
- **Decision Tree:** Nonlinear classification model with optimised tree depth.

## Key Results

The Decision Tree achieved the strongest failure-class performance, with a recall of 85.3%, an F1-score of 0.516 and a 70.8% reduction in false alarms compared with Logistic Regression.

## Technologies Used

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

## Repository Contents

- **dataset/** – Project dataset.
- **notebooks/** – Machine learning implementation and visualisations.
- **results/** – Model evaluation and prediction results.
- **documentation/** – Supporting project documentation.

## How to Run

Install the required Python libraries, open the final Jupyter Notebook in the notebooks folder, ensure the dataset path is correct and run all cells sequentially.

## Conclusion

The results demonstrate the potential of machine learning in supporting predictive maintenance. The Decision Tree provided a better balance between failure detection and false alarms. Further validation using real industrial data is required before deployment.

## Dataset Licence

The AI4I 2020 dataset is available under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence.
