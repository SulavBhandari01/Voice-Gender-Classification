# Voice Gender Classification

## About the Project

This was a group project completed for CS 770 Machine Learning at Wichita State University. We used acoustic features from voice samples to train and compare different machine learning models.

## Dataset

We used the Gender Recognition by Voice dataset from Kaggle. It contains 3,168 voice samples with acoustic features such as frequency, pitch, and spectral information.

Dataset: https://www.kaggle.com/datasets/primaryobjects/voicegender

## Tools Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Models and Results

| Model | Test Accuracy |
| --- | --- |
| Logistic Regression | 97.00% |
| Support Vector Machine | 98.11% |
| K-Nearest Neighbors | 97.79% |
| Perceptron | 96.37% |

SVM performed best among the four classical models.

## My Contributions

- Dataset selection
- Splitting data for training and testing
- Building the Perceptron model
- Adding validation accuracy
- Creating scatter plots for model comparison
- Analyzing results and preparing project documentation

## How to Run

Download the notebook and the dataset from Kaggle. Open the notebook in Jupyter Notebook or Google Colab and run the cells in order.

## Limitations

The project uses pre-extracted acoustic features rather than raw audio. The original plan to generate audio using Tacotron was not completed due to technical issues.

The models classify dataset labels and cannot determine a person's gender identity from their voice.

## Project Members

- Justen Lee
- Sulav Bhandari
- Harsha Vardhan Reddy Kallu
