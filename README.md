# Predicting Academic Resilience in Students with Depression Using Machine Learning

## 📖 Overview

This project develops machine learning models to predict **academic resilience** among students experiencing depression. By analyzing demographic, academic, lifestyle, and mental health factors, the models help identify students who are likely to maintain academic performance despite psychological challenges.

The project compares multiple supervised and unsupervised machine learning algorithms and provides model interpretability using SHAP values.

---

## 🎯 Objectives

- Predict academic resilience in students with depression.
- Compare the performance of various machine learning algorithms.
- Identify the most influential factors affecting resilience.
- Provide explainable AI insights using SHAP.
- Support educational institutions in early intervention strategies.

---

## 📊 Dataset

The project uses the **Cleaned_Student_Depression_Dataset.csv** containing **27,901 student records** with demographic, academic, lifestyle, and mental health information.

### Features

### Demographic
- Gender
- Age

### Academic
- Academic Pressure
- Work Pressure
- Study Satisfaction

### Lifestyle
- Sleep Duration
- Dietary Habits
- Work/Study Hours

### Mental Health
- Suicidal Thoughts
- Family History of Mental Illness
- Financial Stress

### Target Variable
- Academic Resilience

---

## 🛠 Data Preprocessing

The dataset was prepared using:

- Column name standardization
- Label Encoding
- One-Hot Encoding
- Feature Scaling (StandardScaler)
- Train/Test Split (80/20)
- Data quality verification (no missing values)

---

## 🤖 Machine Learning Models

### Classification Models

- Logistic Regression
- Random Forest
- Naïve Bayes
- Decision Tree
- Support Vector Machine (Linear)
- Support Vector Machine (RBF)
- K-Nearest Neighbors (KNN)
- Neural Network (MLP)
- XGBoost
- Gradient Boosting
- AdaBoost
- Ensemble Model

### Regression Models

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor
- Neural Network Regressor
- Decision Tree Regressor
- KNN Regressor
- Gradient Boosting Regressor
- Support Vector Regressor

### Clustering Models

- K-Means
- Hierarchical Clustering
- DBSCAN
- Fuzzy C-Means

---

## 📈 Feature Analysis

Feature importance was analyzed using:

- Mutual Information
- XGBoost Feature Importance
- Correlation Heatmap
- SHAP (SHapley Additive Explanations)

### Most Important Features

- Suicidal Thoughts
- Academic Pressure
- Financial Stress
- Study Satisfaction
- Sleep Duration

---

## 📊 Model Performance

### Best Classification Model

| Model | Accuracy | F1 Score | ROC-AUC |
|-------|----------|----------|---------|
| Gradient Boosting | **91.0%** | **0.911** | **0.934** |

### Best Regression Model

- Neural Network Regressor
- Test R² ≈ **0.999**
- Test MAE ≈ **5.34**

### Best Clustering Model

- K-Means Clustering
- Silhouette Score: **0.844**
- Davies-Bouldin Index: **0.22**

---

## 📉 Evaluation Metrics

Classification models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Regression models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- R² Score

Clustering models were evaluated using:

- Silhouette Score
- Davies-Bouldin Index

---

## 📁 Project Structure

```
├── data/
│   └── Cleaned_Student_Depression_Dataset.csv
│
├── notebooks/
│   └── model_development.ipynb
│
├── models/
│   └── trained_models/
│
├── results/
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── shap_summary.png
│   ├── regression_results.png
│   └── clustering_results.png
│
├── README.md
└── requirements.txt
```

---

## 🚀 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib
- Seaborn
- SHAP
- SciPy

---

## 📌 Key Findings

- Ensemble learning models achieved the highest classification performance.
- Gradient Boosting outperformed other classifiers.
- Neural Networks effectively modeled continuous resilience scores.
- SHAP analysis revealed that suicidal thoughts, academic pressure, and financial stress are the strongest predictors of academic resilience.
- Explainable AI improves transparency and trust in model predictions.

---

## 🔮 Future Work

- Collect longitudinal student data.
- Develop a real-time prediction dashboard.
- Explore Deep Learning and Transformer-based architectures.
- Improve model generalization with external datasets.
- Deploy the model as a web application for educational institutions.

---

## 📚 References

- Student Depression Dataset (Kaggle)
- Scikit-learn Documentation
- XGBoost Documentation
- SHAP Documentation

---

## 👨‍💻 Authors

Research Project:
**Predicting Academic Resilience in Students with Depression Using Machine Learning**

Department of Computer Science and Engineering

United International University

---

## 📄 License

This project is intended for academic and research purposes.

```

This README is suitable for a GitHub repository and clearly presents the project's purpose, methodology, results, and structure.
