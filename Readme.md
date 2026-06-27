# **Minor Project Report**

## ** DIABETES MODEL **

**Diabetes Prediction using Logistic Regression**

---

# 1. Problem Statement

Diabetes is one of the most common diseases affecting people worldwide. Early prediction of diabetes can help doctors and patients take preventive measures before the disease becomes severe. The aim of this project is to build a supervised machine learning model that predicts whether a patient has diabetes based on medical information such as glucose level, blood pressure, BMI, insulin level, age, and other health-related features.

---

# 2. Project Objective

The main objectives of this project are:

* To understand the complete machine learning workflow.
* To preprocess a real-world dataset.
* To perform Exploratory Data Analysis (EDA).
* To train a supervised machine learning model.
* To evaluate the model using classification metrics.
* To save the trained model for future use.

---

# 3. Dataset Description

**Dataset Name:** Pima Indians Diabetes Dataset

**Source:** Kaggle

https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

### Dataset Information

* Total Records: **768**
* Total Features: **8 Input Features**
* Target Column: **Outcome**

### Features

| Feature                  | Description                    |
| ------------------------ | ------------------------------ |
| Pregnancies              | Number of pregnancies          |
| Glucose                  | Blood glucose concentration    |
| BloodPressure            | Blood pressure value           |
| SkinThickness            | Skin fold thickness            |
| Insulin                  | Insulin level                  |
| BMI                      | Body Mass Index                |
| DiabetesPedigreeFunction | Diabetes hereditary score      |
| Age                      | Age of patient                 |
| Outcome                  | 0 = Non-Diabetic, 1 = Diabetic |

---

# 4. Data Preprocessing

The following preprocessing steps were performed:

* Loaded the dataset using Pandas.
* Checked the shape of the dataset.
* Displayed the first five rows.
* Checked column names.
* Displayed dataset information.
* Checked missing values.
* Checked duplicate records.
* Displayed statistical summary.
* Split the dataset into input features (X) and target variable (y).
* Divided the dataset into training (80%) and testing (20%).
* Applied StandardScaler to normalize the feature values.

These preprocessing steps help improve the quality of data before training the machine learning model.

---

# 5. Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset before training the model.

The following visualizations were created:

* Histogram
* Correlation Heatmap
* Count Plot of Outcome
* Confusion Matrix

### Observations

* Most patients belong to the non-diabetic class.
* Glucose has a strong relationship with the target variable.
* BMI also shows moderate correlation with diabetes.
* Most numerical features are positively distributed.

<img width="1320" height="767" alt="image" src="https://github.com/user-attachments/assets/730ea818-5036-4c2e-99fc-2914f3358082" />
<img width="1242" height="345" alt="image" src="https://github.com/user-attachments/assets/f83ddddd-a248-45fd-b9b2-c63dc53a5ac7" />

<img width="808" height="592" alt="image" src="https://github.com/user-attachments/assets/cd370e03-af5d-4c94-89f3-4c3db9746de1" />

<img width="690" height="613" alt="image" src="https://github.com/user-attachments/assets/704c4f21-27a4-4826-aaee-076bafc97e55" />


---

# 6. Model Used

The machine learning algorithm used in this project is **Logistic Regression**.

### Why Logistic Regression?

* Simple to understand.
* Suitable for binary classification.
* Fast to train.
* Gives good accuracy on medical datasets.
* Commonly used by beginners learning machine learning.

---

# 7. Training Process

The following steps were followed:

1. Import required libraries.
2. Load the dataset.
3. Perform preprocessing.
4. Split the dataset.
5. Scale the features.
6. Train Logistic Regression using training data.
7. Predict results on testing data.
8. Evaluate the model.
9. Save the trained model using Pickle.

---

# 8. Evaluation Metrics and Results

The model was evaluated using the following metrics:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

### Accuracy

Accuracy = ** 0.753 (76%)**

### Classification Report
<img width="726" height="196" alt="image" src="https://github.com/user-attachments/assets/73cf6399-ae97-4384-99c0-cf3631566490" />


### Confusion Matrix

<img width="716" height="607" alt="image" src="https://github.com/user-attachments/assets/b229de21-87ea-43e6-bc08-383b5d0dc4bf" />


### Result Analysis

The Logistic Regression model was able to classify diabetic and non-diabetic patients with good accuracy. The evaluation metrics indicate that the model performs well on unseen test data. The confusion matrix shows that most patients were correctly classified, while a small number of predictions were incorrect. Overall, the model demonstrates satisfactory performance for a beginner-level supervised machine learning project.

---

# 9. Conclusion

In this project, a supervised machine learning model was developed to predict diabetes using patient medical information.

The dataset was successfully preprocessed, explored through data visualization, and used to train a Logistic Regression model. The trained model was evaluated using standard classification metrics and saved as a `.pkl` file for future use.

This project helped in understanding the complete machine learning workflow, including preprocessing, visualization, model training, evaluation, and model saving.

---

# 10. Future Scope

The project can be improved by:

* Training more machine learning algorithms such as Decision Tree, Random Forest, Support Vector Machine, and K-Nearest Neighbors.
* Performing feature selection.
* Using larger medical datasets.
* Deploying the trained model as a web application using Flask or Streamlit.
* Improving prediction accuracy through hyperparameter tuning.

---

# 11. References

1. Kaggle – Pima Indians Diabetes Dataset
2. Scikit-learn Documentation
3. Pandas Documentation
4. NumPy Documentation
5. Matplotlib Documentation
6. Seaborn Documentation

---

# Project Files Submitted

* Diabetes_Prediction.ipynb
* diabetes.csv
* logistic_model.pkl
* README.md
* EDA graphs
* Confusion Matrix
* Classification Report
* Project Report (PDF)

---

# Declaration

I hereby declare that this project has been completed by me as part of the Minor Project for the Machine Learning course. The work submitted is based on my understanding of the concepts learned during the course and the references mentioned above.
