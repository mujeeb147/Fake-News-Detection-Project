# 📰 Fake News Detection Project

## 📌 Project Overview
This project investigates the use of **machine learning** and **deep learning** models to detect fake news articles. The system classifies news articles as **Fake** or **Real** using text classification techniques.

---

## 🎯 Project Objectives
- Build fake news classification models  
- Compare machine learning and deep learning approaches  
- Evaluate model performance using classification metrics  
- Analyse strengths and limitations of each model  

---

## 📂 Dataset
This project uses the **ISOT Fake News Dataset**.

Dataset Source:  
https://onlineacademiccommunity.uvic.ca/isot/2022/11/27/fake-news-detection-datasets/

Dataset preparation steps:
- Balanced dataset created
- Duplicate articles removed
- Only relevant columns (**text** and **label**) used

---

## ⚙️ Models Used

### Machine Learning Models
- **Multinomial Naive Bayes**
- **Logistic Regression**
- **Random Forest**

### Deep Learning Model
- **DistilBERT Transformer Model**

---

## 🛠 Technologies Used
- Python  
- Scikit-learn  
- PyTorch  
- Hugging Face Transformers  
- Pandas  
- Matplotlib  

---

## 📊 Evaluation Methods
Models were evaluated using:

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Confusion Matrix  
- ROC-AUC Curve 
