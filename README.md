# 🎓 Context-Aware Recommendation System for LMS

A machine learning system designed for personalized subject recommendation in Learning Management Systems (LMS).  
The model predicts suitable subjects for students by analyzing academic performance, contextual parameters, and demographic attributes.

This project includes:

- ✔️ Full data preprocessing pipeline  
- ✔️ SMOTE for class imbalance  
- ✔️ Model training (SVM, AdaBoost, Random Forest)  
- ✔️ Confusion matrices + ROC curves  
- ✔️ Performance comparison table  
- ✔️ 97% accuracy with Random Forest  

---

## 🌟 Features

- Predicts recommended subject from 6 categories  
- Handles missing values, encoding, scaling, and outlier cleaning  
- Balances dataset using SMOTE  
- Trains & compares three ML models  
- Includes complete Jupyter Notebook  
- Provides visualizations (CM, ROC curves, feature correlations)  
- Built for integration with LMS platforms  

---

## 📊 Dataset

The dataset contains **20,000 records** and **23 features**, including:

### Student Information  
- UserID  
- Age  
- Gender  

### Academic Performance  
- ISA1 marks (six subjects)  
- ISA2 marks (six subjects)  

### Contextual Features  
- Weeks to event  

### Target  
- Recommended subject (six classes)

---

## 🔧 Preprocessing Steps

1. Missing value handling  
2. Outlier detection  
3. Label encoding  
4. Feature scaling  
5. SMOTE oversampling  
6. Train-test split  

---

## 🧠 Machine Learning Models

The following models were trained and tested:

- Support Vector Machine (SVM)  
- AdaBoost Classifier  
- Random Forest Classifier (best performer)

---

## 📈 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | AUC |
|-------|----------|-----------|--------|----------|-----|
| SVM | 92% | 92% | 92% | 92% | 0.99 |
| AdaBoost | 90% | 90% | 90% | 90% | 0.96 |
| **Random Forest** | **97%** | **97%** | **97%** | **97%** | **0.99** |

Random Forest achieved the best performance across all metrics.

---

## 📊 Visual Outputs (in Notebook)

- Confusion Matrices  
- ROC Curves  
- Classification Reports  
- Heatmaps (correlation matrix)  
- Dataset distribution plots  

---

## 📦 Requirements
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- imbalanced-learn

---

## 🔮 Future Scope
- Add deep-learning models (ANN, LSTM)
- Create REST API (Flask/FastAPI)
- Build interactive LMS dashboard
- Add student feedback-driven retraining
- Expand dataset across semesters

---

## 👨‍💻 Contributors
- Atharva Bhatkande
- **Amogh Kulkarni**
- Aarya U. Ningaraddiyavar
- Anika V. Malige
- Guide: **Veena Badiger**
---

## ⭐ Support

If this project was helpful, please **star the repository**!

---
