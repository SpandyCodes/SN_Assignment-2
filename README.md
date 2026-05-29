# Student Performance Predictor — Task 2

## Train a Linear Regression Model

This repository contains Task 2 of the Student Performance Predictor project.  
The objective of this task is to train a Linear Regression model to predict student exam scores based on study hours.

---

## 📌 Objective

The goal of this task is to:
- Split the dataset into training and testing data
- Train a Linear Regression model
- Learn the relationship between study hours and exam scores
- Understand model coefficients and intercept

---

## 🛠️ Technologies Used

- Python
- pandas
- scikit-learn
- Google Colab / Jupyter Notebook

---

## 📂 Dataset

Public dataset used:

Student Scores Dataset : "https://raw.githubusercontent.com/AdiPersonalWorks/Random/master/student_scores%20-%20student_scores.csv"

Dataset contains:
- Study Hours
- Student Scores

The dataset is widely used for beginner Machine Learning projects involving Linear Regression.

---

## 📖 Task Performed

### Data Preparation
The dataset was divided into:
- Training Data (80%)
- Testing Data (20%)

This helps the model learn from one portion of data and test its performance on unseen data.

### Model Training
A Linear Regression model was trained using:
- Study Hours as input feature
- Student Scores as target output

### Parameter Analysis
After training, the following model parameters were obtained:
- Slope (Coefficient)
- Intercept

These values represent the mathematical relationship between study hours and exam scores.

---

## 📊 Key Observations

- The model identified a positive relationship between study hours and scores.
- As study hours increase, predicted scores also increase.
- Linear Regression successfully fits the dataset.

---

## 📈 Machine Learning Concept Used

### Linear Regression

Linear Regression is a supervised Machine Learning algorithm used for predicting continuous numerical values.

In this project:
- Input → Study Hours
- Output → Exam Score

The algorithm finds the best-fit straight line between the variables.

---

## 🎯 Learning Outcomes

Through this task, the following concepts were learned:

- Feature and target selection
- Training and testing split
- Model training
- Linear Regression fundamentals
- Understanding coefficients and intercept

---