# Heart Disease Prediction Using Machine Learning

This project develops and compares multiple machine learning models to predict the presence of heart disease using clinical data from the UCI Cleveland Heart Disease dataset. The objective is to identify the most reliable model while also understanding which clinical features are most strongly associated with heart disease.

---

## Project Overview

Cardiovascular disease remains one of the leading causes of death worldwide. Early identification of high-risk patients can support timely diagnosis and intervention. In this project, a complete machine learning workflow was implemented, including exploratory data analysis, feature engineering, dimensionality reduction, model tuning, statistical testing, and comparative evaluation.

---

## Dataset

- **Source:** UCI Cleveland Heart Disease Dataset
- **Observations:** 303 patients
- **Target Variable:** Binary - Presence or absence of heart disease
- **Features:** 5 Numerical and 8 categorical - Age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, ECG results, maximum heart rate, exercise-induced angina, ST depression, and others.

---

## Methodology

1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. One-Hot Encoding of Categorical Variables
4. Stratified 80/20 Train-Test Split
5. Standardization of Numerical Features
6. Principal Component Analysis (PCA)
7. Model Training and Hyperparameter Tuning
8. Stratified 10-Fold Cross-Validation
9. Statistical Significance Testing using Wilcoxon Signed-Rank Test

---

## Models Evaluated

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine
- K-Nearest Neighbors

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

---

## Key Visualizations

![Correlation Heatmap](fig4_correlation_heatmap_reversed.png)
![Confusion Matrices](fig10_confusion_matrices.png)
![ROC Curves](fig11_roc_curves.png)
![Performance Comparison](fig13_performance_bar.png)
![Feature Importance](fig6_feature_importance.png)
![Wilcoxon Heatmap](fig15_wilcoxon_heatmap_custom.png)

---

## Key Findings

- Random Forest achieved the strongest overall predictive performance.
- Clinical variables such as chest pain type, maximum heart rate, ST depression, and exercise-induced angina were among the most important predictors.
- Wilcoxon signed-rank tests were used to assess whether observed performance differences were statistically significant.
- Several models performed comparably, indicating multiple viable approaches depending on interpretability and deployment needs.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## How to Run

1. Clone the repository.
2. Install required packages.
3. Open the Jupyter notebook.
4. Run all cells sequentially.

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook
