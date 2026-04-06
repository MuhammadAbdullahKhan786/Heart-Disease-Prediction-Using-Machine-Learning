# Heart-Disease-Prediction-Using-Machine-Learning

## 📌 Overview
This project focuses on predicting the presence of heart disease using clinical and lifestyle data. The goal is to develop a machine learning model that can assist in early detection and support data-driven healthcare decisions.

---

## 📊 Dataset
The dataset contains patient-level clinical and lifestyle information, including:

- Age
- Gender
- Blood Pressure
- Cholesterol Level
- Exercise Habits
- Smoking
- Family Heart Disease
- Diabetes
- BMI
- High Blood Pressure
- Alcohol Consumption
- Stress Level
- Sleep Hours
- Sugar Consumption
- Triglyceride Level
- Fasting Blood Sugar
- CRP Level
- Homocysteine Level

**Target Variable:**
- `Heart Disease Status` (Yes / No)

---

## ⚙️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

## 🔍 Project Workflow

### 1. Data Preprocessing
- Handled missing values using imputation techniques
- Separated numerical and categorical features
- Applied scaling to numerical features
- Applied one-hot encoding to categorical features

### 2. Exploratory Data Analysis (EDA)
- Visualized class distribution
- Performed correlation analysis on numerical features

### 3. Model Development
Implemented and compared:
- Decision Tree Classifier
- Support Vector Machine (SVM)
- Random Forest Classifier

### 4. Handling Class Imbalance
- Observed imbalance in target classes (majority: No, minority: Yes)
- Applied class-weighted models to improve minority class detection

### 5. Threshold Tuning
- Used predicted probabilities to adjust classification threshold
- Improved recall for positive (heart disease) cases

### 6. Model Evaluation
Evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## 📈 Results

- Default models achieved ~80% accuracy but failed to detect positive cases
- After applying class balancing:
  - Accuracy reduced (~55–75%)
  - Recall for heart disease cases improved
- Threshold tuning further enhanced detection of positive cases

---

## ⚠️ Key Insights
- Accuracy alone is not sufficient for healthcare models
- Class imbalance significantly affects model performance
- Recall is critical to minimize false negatives in medical predictions
- Threshold tuning is an effective way to improve sensitivity

---

## 🚀 Future Improvements
- Hyperparameter tuning for better model performance
- Use of advanced models (XGBoost, Gradient Boosting)
- Feature selection to reduce noise
- Deployment using Streamlit for real-time prediction

---

## 📂 Project Structure
```
heart-disease-prediction/
│
├── data/
│   └── heart_disease.csv
├── notebook/
│   └── heart_disease_prediction.ipynb
├── model/
│   └── model.pkl
├── README.md
```

---

## 🎯 Conclusion
This project demonstrates how machine learning can be applied to healthcare data for disease prediction. It highlights the importance of handling class imbalance and evaluating models beyond accuracy, focusing on recall and real-world applicability.

---

## 👨‍💻 Author
Muhammad Abdullah Khan  
Aspiring Data Scientist | AI in Healthcare
