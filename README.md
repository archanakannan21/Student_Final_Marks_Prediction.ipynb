# 🎓 Student Final Marks Prediction using Machine Learning

## 📌 Project Overview

This project uses Machine Learning to predict a student's final examination marks based on three important academic factors: Study Hours, Attendance Percentage, and Internal Assessment Marks. A Linear Regression model is trained on historical student data to estimate the expected final marks.

## 🎯 Objective

The main objective of this project is to build a predictive model that helps estimate students' final marks using academic performance indicators. This can assist educators and students in understanding how different factors influence academic success.

## 🚀 Features

* Upload and read student dataset using Google Colab.
* Data preprocessing using Pandas.
* Split dataset into training and testing sets.
* Train a Linear Regression model.
* Predict final examination marks.
* Evaluate model performance using the R² score (accuracy).

## 🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* Scikit-learn (sklearn)

## 📂 Dataset

The dataset contains the following attributes:

* Study Hours
* Attendance (%)
* Internal Marks
* Final Marks (Target Variable)

## ⚙️ Machine Learning Algorithm

**Linear Regression**

Linear Regression is used to identify the relationship between Study Hours, Attendance, Internal Marks, and Final Marks. After training, the model predicts the expected final marks for new student data.

## ▶️ How to Run

1. Upload the dataset (.csv) in Google Colab.
2. Import the required Python libraries.
3. Load the dataset using Pandas.
4. Split the dataset into training and testing data.
5. Train the Linear Regression model.
6. Enter new student values for prediction.
7. View the predicted final marks and model performance.

## 📈 Sample Prediction

Input:

* Study Hours = 7
* Attendance = 90%
* Internal Marks = 26

Output:

* Predicted Final Marks = Model Prediction

## 📌 Future Improvements

* Develop a web application using Flask or Streamlit.
* Compare multiple Machine Learning algorithms.
* Improve prediction accuracy with a larger dataset.
* Add graphical visualization for better analysis.

## ✅ Conclusion

This project demonstrates how Machine Learning can be applied in the education domain to predict students' academic performance. By using Linear Regression, the model learns the relationship between study habits and academic results, providing meaningful predictions that can support students and educators.
