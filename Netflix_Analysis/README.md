# 🎬 Netflix Movies & TV Shows – Machine Learning Project

## 📌 Project Overview
This project demonstrates the application of supervised machine learning algorithms on the Netflix Movies and TV Shows dataset. Both regression and classification problems are solved to analyze content characteristics and build predictive models.

---

## 🎯 Problem Statement
- Predict IMDb ratings using regression algorithms.
- Classify Netflix content as Movie or TV Show using a classification algorithm.

---

## 📂 Dataset
- **Source:** Netflix Movies & TV Shows Dataset
- **Rows Used:** First 50 records
- **Features Used:**
  - release_year
  - runtime
  - imdb_score
  - imdb_votes
- **Target Variables:**
  - Regression → imdb_score
  - Classification → type (Movie / Show)

---

## 🛠 Tools & Technology Stack
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Scikit-learn  
- **IDE:** Jupyter Notebook / VS Code  

---

## 🧠 Machine Learning Algorithms

### Regression
- Multiple Linear Regression
- K-Nearest Neighbors (KNN) Regression

### Classification
- Logistic Regression

---

## 🔄 Data Preprocessing
- Selected numerical features
- Handled missing values
- Applied feature scaling using StandardScaler
- Encoded categorical variable using get_dummies()

---

## 📊 Model Evaluation & Visualization

### Regression Evaluation
- Actual vs Predicted IMDb Score plots
- Mean Squared Error (MSE)
- R² Score
- K vs MSE plot for KNN

### Classification Evaluation
- Accuracy Score
- Confusion Matrix
- ROC Curve and AUC Score

All visualizations were generated using Matplotlib.

---

## 📌 Inference
- Linear Regression provides a baseline model.
- KNN Regression captures non-linear patterns effectively.
- Logistic Regression accurately classifies Movies and TV Shows.
- Feature scaling significantly improves model performance.

---

## ✅ Conclusion
This project showcases the practical use of regression and classification algorithms on real-world data. It highlights the importance of preprocessing, visualization, and model evaluation in machine learning workflows.

---

## 🚀 Future Enhancements
- Use the complete dataset
- Add text feature analysis using TF-IDF
- Perform hyperparameter tuning
- Experiment with advanced models
- Build an end-to-end ML pipeline

---

## 📁 Project Structure
