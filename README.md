
# Machine Learning Assignment 2
## Income Classification using Machine Learning

### A. Problem Statement

The objective of this project is to develop and evaluate
multiple machine learning classification models to predict
whether an individual's annual income is above or below
$50,000 based on demographic and employment-related
attributes.

This is a binary classification problem.

### B. Dataset Description

Dataset Name: Adult Income Dataset

Source: UCI Machine Learning Repository

Dataset Link:
https://archive.ics.uci.edu/dataset/2/adult

The dataset contains demographic and employment-related
information used to predict an individual's income category.

Original dataset:
- Records: 48,842
- Input features: 14
- Target variable: income
- Classification type: Binary classification

Target classes:
- <=50K: Income less than or equal to $50,000
- >50K: Income greater than $50,000

Feature types:
- Numerical features: 6
- Categorical features: 8

Missing values were identified in workclass, occupation
and native-country.

After target-label standardization and duplicate removal,
the dataset contained 48,794 records.

Final class distribution:
- <=50K: 37,113 records
- >50K: 11,681 records

### C. GitHub Repository Link

Repository Link: [ADD YOUR GITHUB REPOSITORY URL HERE]

Repository contains:
- Complete source notebook
- requirements.txt
- README.md
- test_data.csv
- Saved trained model files
- Model comparison results
- Performance visualization

### D. Models Used and Evaluation

Five classification models were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. K-Nearest Neighbors (KNN)
4. Gaussian Naive Bayes
5. Random Forest Classifier (Ensemble)

#### Data Preprocessing

The following preprocessing steps were performed:

1. Missing values were identified.
2. Duplicate records were removed.
3. Numerical missing values were handled using median imputation.
4. Categorical missing values were handled using mode imputation.
5. Categorical variables were encoded using One-Hot Encoding.
6. Numerical features were scaled using StandardScaler.
7. Dataset was divided into 80% training and 20% testing.
8. Stratified sampling was used to preserve class distribution.
9. Random state was fixed at 42.
10. Preprocessing was fitted only on training data to prevent
    data leakage.

A ColumnTransformer and Pipeline were used to organize
the preprocessing operations.

#### Model Configurations

- Logistic Regression: max_iter=1000
- Decision Tree: random_state=42
- KNN: n_neighbors=5
- Gaussian Naive Bayes: Default configuration
- Random Forest: n_estimators=200, random_state=42

#### Model Performance Comparison

| ML Model Name | Accuracy | AUC | Precision | Recall | F1 Score | MCC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8556 | 0.9101 | 0.7403 | 0.6113 | 0.6696 | 0.5827 |
| Decision Tree | 0.8165 | 0.7561 | 0.6114 | 0.6404 | 0.6255 | 0.5043 |
| KNN | 0.8393 | 0.8677 | 0.6829 | 0.6139 | 0.6465 | 0.5442 |
| Naive Bayes | 0.6024 | 0.8195 | 0.3692 | 0.9324 | 0.5289 | 0.3761 |
| Random Forest | 0.8557 | 0.9075 | 0.7290 | 0.6323 | 0.6772 | 0.5874 |

#### Graphical Representation

The performance of all five models is compared using
the following six evaluation metrics:

- Accuracy
- AUC
- Precision
- Recall
- F1 Score
- Matthews Correlation Coefficient (MCC)

Refer to model_performance_comparison.png.

#### Observations on Model Performance

| ML Model Name | Observation |
|---|---|
| Logistic Regression | Achieved the highest AUC (0.9101) and precision (0.7403), showing strong discrimination and reliable positive predictions. |
| Decision Tree | Recorded the lowest accuracy (0.8165) and AUC (0.7561), indicating comparatively weaker performance. |
| KNN | Achieved moderate performance with accuracy of 0.8393 and AUC of 0.8677. |
| Naive Bayes | Achieved the highest recall (0.9324), but its precision was low (0.3692), indicating many false-positive predictions. |
| Random Forest | Achieved the highest accuracy (0.8557), F1 score (0.6772) and MCC (0.5874), demonstrating the best overall balance. |

#### Overall Winner

Random Forest is selected as the overall winner because
it achieved the highest F1 score and MCC, along with
the highest accuracy.

Logistic Regression achieved the highest AUC and precision.
The accuracy difference between Random Forest and
Logistic Regression is negligible.

### Execution Instructions

1. Clone or download this repository.
2. Install the required dependencies:

   pip install -r requirements.txt

3. Open the Google Colab notebook or Jupyter Notebook.
4. Execute the notebook cells sequentially.
5. The notebook downloads the UCI Adult Income Dataset
   and performs preprocessing, model training and evaluation.

### Project Files

- README.md: Project documentation
- requirements.txt: Required Python libraries
- test_data.csv: Held-out test dataset
- model_comparison_results.csv: Evaluation results
- model_performance_comparison.png: Performance graphs
- model/: Saved trained classification models

