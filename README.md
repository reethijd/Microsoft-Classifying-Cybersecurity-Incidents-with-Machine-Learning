# Cybersecurity Incident Triage Prediction 🚨

## 🧠 Objective
This project aims to build a machine learning model that classifies cybersecurity incidents as:
- True Positive (TP)
- Benign Positive (BP)
- False Positive (FP)

Using the GUIDE dataset from Microsoft, the model helps prioritize incidents for quicker response.

## 📦 Dataset
- Size: 9.5 million+ rows (train), 1 lakh rows (test)
- Target: `IncidentGrade`
- Features: 45 columns including binary, categorical, and multi-label

## 🛠️ Methodology
- Data cleaning & preprocessing
- Encoding categorical/multi-label data
- Train-validation split
- Model training using LightGBM
- Cross-validation with StratifiedKFold
- Final test set evaluation

## 📈 Model Used
- LightGBM Classifier
- Evaluation Metrics:
  - Accuracy
  - Macro-F1 Score
  - Precision
  - Recall

## ✅ Conclusion
LightGBM performed best and was selected as the final model. It showed high accuracy and generalization across unseen data.

