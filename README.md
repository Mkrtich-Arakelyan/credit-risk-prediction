[README(1).md](https://github.com/user-attachments/files/28113461/README.1.md)
# Credit Risk Classification

This repository contains a machine learning homework project on credit risk classification using the Statlog German Credit dataset from the UCI Machine Learning Repository.

The objective is to classify loan applicants as either good credit risk or bad credit risk based on financial and personal attributes such as checking account status, credit duration, credit amount, savings status, employment duration, housing, age, and job type.

## Files

* `credit\_risk\_notebook.ipynb` — Jupyter notebook containing the full implementation, preprocessing, model training, evaluation, and visualizations.
* `Credit\_risk\_report.pdf` — written report explaining the dataset, preprocessing steps, implemented models, results, and conclusions.

## Dataset

The project uses the Statlog German Credit dataset.

* Observations: 1,000 applicants
* Features: 20 credit-related attributes
* Target variable:

  * `0` = good credit risk
  * `1` = bad credit risk

The original target labels were converted from `1` and `2` into `0` and `1` for binary classification. The original feature names were also renamed from generic names such as `Attribute1`, `Attribute2`, etc. into more descriptive names.

## Preprocessing

The main preprocessing steps were:

* Renaming columns to meaningful feature names
* Converting categorical variables using one-hot encoding
* Standardizing features for scale-sensitive models
* Discretizing continuous variables for discrete Naive Bayes
* Splitting the dataset into training and test sets using an 80/20 split
* Fixing the random state for reproducibility

## Models Implemented

The following models were implemented and compared:

* k-Nearest Neighbors (KNN)
* Naive Bayes
* Basic Linear Classifier
* Logistic Regression
* Linear Discriminant Analysis (LDA)
* Quadratic Discriminant Analysis (QDA)
* Decision Tree

Most models were implemented from scratch as part of the homework requirements.

## Evaluation Metrics

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion matrices

Accuracy was useful for general comparison, while F1-score was important because it gives a more balanced view of performance across both good and bad credit risk classes.

## Main Results

The final results showed that the models had relatively close performance, with test accuracies ranging from approximately 0.71 to 0.79.

* KNN achieved the highest test accuracy: `0.790`
* QDA achieved the highest macro F1-score: `0.709`
* KNN had a slightly lower macro F1-score: `0.708`
* The Basic Linear Classifier had the weakest overall performance

Overall, no model clearly dominated across all metrics. KNN performed best by accuracy, while QDA provided the best balance by macro F1-score.

## How to Run

Install the required Python packages:

```bash
pip install numpy pandas matplotlib
```

Then open and run the notebook:

```bash
jupyter notebook credit\_risk\_notebook.ipynb
```

or open it directly in JupyterLab / VS Code.

## Report

The full written report is included as:

```text
Credit\_risk\_report.pdf
```

It contains a more detailed explanation of preprocessing, model implementation, hyperparameter choices, visualizations, confusion matrices, and final observations.

## Dataset Source

UCI Machine Learning Repository: Statlog German Credit Data  
https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data

