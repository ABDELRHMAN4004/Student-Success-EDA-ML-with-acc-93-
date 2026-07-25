# Student Success Prediction using Machine Learning 📚🤖

## 📌 Project Overview

This project focuses on analyzing the factors that influence students' academic performance and building a Machine Learning regression model to predict students' exam scores.

The project includes a complete Data Science workflow:

* Data Understanding
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Data Encoding
* Machine Learning Modeling
* Model Evaluation
* Model Saving for Future Use

The goal is to identify the key factors affecting student success and develop a predictive model that estimates exam scores based on academic, behavioral, and socioeconomic factors.

---

# 📂 Dataset Description

Dataset:
**Student Success Factors and Insights**

Source:
Kaggle Dataset

The dataset contains information about students' academic performance and personal factors.

### Dataset Features:

| Feature                    | Description                        |
| -------------------------- | ---------------------------------- |
| Hours_Studied              | Number of study hours              |
| Attendance                 | Student attendance percentage      |
| Previous_Scores            | Previous academic scores           |
| Sleep_Hours                | Average sleeping hours             |
| Tutoring_Sessions          | Number of tutoring sessions        |
| Motivation_Level           | Student motivation level           |
| Parental_Involvement       | Level of parental involvement      |
| Access_to_Resources        | Availability of learning resources |
| Internet_Access            | Internet availability              |
| Extracurricular_Activities | Participation in activities        |
| Family_Income              | Family income level                |
| Teacher_Quality            | Teacher quality level              |
| School_Type                | Public or private school           |
| Peer_Influence             | Effect of peers                    |
| Learning_Disabilities      | Learning disability status         |
| Distance_from_Home         | Distance from home                 |
| Gender                     | Student gender                     |
| Exam_Score                 | Target variable                    |

---

# 🔍 Exploratory Data Analysis (EDA)

The dataset was explored to answer important analytical questions:

### Descriptive Analysis

* Average study hours among students.
* Average attendance rate.
* Distribution of exam scores.
* Percentage of students receiving tutoring.
* Sleep hours comparison between male and female students.
* Distribution of public and private schools.

### Correlation Analysis

The following relationships were analyzed:

* Study hours vs exam scores.
* Attendance vs academic performance.
* Previous scores vs current exam scores.
* Sleep hours impact on exam results.
* Internet access effect on achievement.
* Extracurricular activities impact.
* Motivation level and family income influence.

### Comparative Analysis

Performance differences were analyzed based on:

* Gender.
* School type.
* Learning disabilities.
* Distance from home.

---

# 🧹 Data Preprocessing

The following preprocessing steps were applied:

### Missing Values Handling

* Checked missing values.
* Converted and handled categorical missing values.

### Duplicate Checking

* Verified duplicate records.
* No duplicated rows were found.

### Outlier Detection

Outliers were detected using the IQR method.

Affected features:

* Hours Studied
* Tutoring Sessions
* Exam Score

Outliers were treated using value clipping.

---

# 🔠 Feature Encoding

Categorical features were transformed into numerical format using:

### Binary Encoding

Applied to:

* Extracurricular Activities
* Internet Access
* School Type
* Peer Influence
* Learning Disabilities
* Gender

### Label Encoding

Applied to:

* Parental Involvement
* Access to Resources
* Motivation Level
* Family Income
* Teacher Quality

### One-Hot Encoding

Applied to:

* Parental Education Level
* Distance From Home

---

# 🤖 Machine Learning Model

## Gradient Boosting Regressor

The model was trained to predict:

**Target: Exam Score**

### Model Configuration

```python
GradientBoostingRegressor(
    n_estimators=300
)
```

---

# 📊 Model Evaluation

The model performance was evaluated using:

* R² Score
* RMSE

## Results

| Metric     | Score |
| ---------- | ----: |
| Train R²   | 0.948 |
| Test R²    | 0.930 |
| Train RMSE | 0.770 |
| Test RMSE  | 0.886 |

The model achieved strong predictive performance, demonstrating that machine learning can effectively estimate student academic outcomes.

---

# 📈 Visualizations

The project includes visual analysis such as:

* Exam score distribution.
* Correlation heatmaps.
* Regression plots.
* Score comparison across different categories.
* Actual vs Predicted exam scores.

Example:

```
images/
│
├── correlation_heatmap.png
├── score_distribution.png
├── actual_vs_predicted.png
└── feature_importance.png
```

---

# 💾 Model Saving

The trained model was saved using Joblib:

```python
joblib.dump(model_1, "exam_score_model.pkl")
```

Saved files:

```
exam_score_model.pkl
exam_score_dataset_clean.csv
```

---

# 🛠️ Technologies Used

## Programming Language

* Python

## Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Category Encoders
* Joblib

---

# 🚀 Project Workflow

```
Dataset
   |
   ↓
Data Understanding
   |
   ↓
Data Cleaning
   |
   ↓
Exploratory Data Analysis
   |
   ↓
Feature Engineering
   |
   ↓
Encoding
   |
   ↓
Train/Test Split
   |
   ↓
Feature Scaling
   |
   ↓
Machine Learning Model
   |
   ↓
Evaluation
   |
   ↓
Model Saving
```

---

# 🎯 Key Findings

* Students' previous scores have a strong relationship with current performance.
* Attendance contributes positively to academic achievement.
* Motivation level and learning resources influence student success.
* The Gradient Boosting model successfully predicts exam scores with high accuracy.

---

# 👨‍💻 Author

**Abdelrhman Khalil Abdallah**

AI & Machine Learning Student

---

# ⭐ Future Improvements

* Compare multiple regression models.
* Apply hyperparameter tuning.
* Build an interactive prediction dashboard.
* Deploy the model using FastAPI or Streamlit.
