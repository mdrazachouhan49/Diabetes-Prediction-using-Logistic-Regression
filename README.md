# Diabetes Prediction using Logistic Regression

## Overview
This project implements an end-to-end **binary classification system** to predict the likelihood of diabetes using clinical and demographic features. It covers the full machine learning lifecycle—from data preprocessing and model training to deployment via a Streamlit web application.

The solution is designed to be **interpretable, reproducible, and deployable**, making it suitable for both academic learning and real-world ML workflows.

---

## Problem Statement
Early detection of diabetes is critical for preventing long-term health complications.  
The objective of this project is to build a reliable machine learning model that predicts whether a patient is diabetic based on medical attributes.

---

## Dataset Description
The model uses structured tabular data containing the following features:

- Pregnancies  
- Glucose  
- Blood Pressure  
- Skin Thickness  
- Insulin  
- BMI  
- Diabetes Pedigree Function  
- Age  

**Target Variable:**  
- `0` → Not Diabetic  
- `1` → Diabetic  

---

## Methodology

### 1. Data Preprocessing
- Handled invalid zero values in medical features
- Performed feature scaling using **StandardScaler**
- Ensured numerical stability for logistic regression

### 2. Model Selection
- **Logistic Regression** was chosen due to:
  - Interpretability
  - Strong baseline performance for binary classification
  - Probability output for risk assessment

### 3. Model Training
- Train-test split applied
- Model trained on scaled features
- Hyperparameters kept simple to avoid overfitting

### 4. Model Evaluation
Evaluation metrics include:
- Accuracy
- Precision & Recall
- Confusion Matrix
- Probability-based predictions (`predict_proba`)

---

## Model Artifacts
The trained components are serialized for production use:

logreg_model.pkl # Trained Logistic Regression model
scaler.pkl # Feature scaler used during training


These ensure **consistent preprocessing during inference**.

---

## Deployment (Streamlit App)
A lightweight Streamlit application allows real-time predictions.

### Key Features
- Interactive input sliders
- Probability-based prediction output
- Clear classification feedback (Diabetic / Not Diabetic)

### Run the App Locally
```bash
pip install streamlit scikit-learn joblib numpy
streamlit run log_app.py
```
---
### Project Structure

├── Logistic_Regression.ipynb
├── logreg_model.pkl
├── scaler.pkl
├── log_app.py
├── README.md

---

### Tech Stack

**Python**

**NumPy**

**Scikit-learn**

**Joblib**

**Streamlit**

---
### Key Insights

Logistic Regression performs well on structured medical data

Feature scaling is essential for stable convergence

Probability outputs improve interpretability in healthcare use cases

---

### Limitations

No hyperparameter tuning applied

Assumes clean and complete input data

Not validated on external datasets
---

### Future Improvements

Hyperparameter optimization

ROC-AUC based threshold tuning

Model comparison (Random Forest, XGBoost)

Cloud deployment (Docker / AWS / GCP)

---

### Reproducibility

All preprocessing steps and trained artifacts are included, enabling consistent results across environments.

---

### Author

Md. Raza
