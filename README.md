# 🎓 Student Placement Prediction using Logistic Regression

A Machine Learning project that predicts whether a student is likely to be placed during campus recruitment using academic performance and employability-related features.

---

## 📌 Problem Statement

A university's placement cell wants to predict which students are likely to be placed in campus recruitment based on academic and employability factors.

---

## 🎯 Business Objective

Develop a Logistic Regression classification model to predict student placement status so that the placement cell can identify students who may need additional training and support before campus recruitment.

---

## 📂 Dataset Information

- **Dataset Name:** Campus Recruitment Dataset
- **Source:** Kaggle (benroshan)
- **Link:** https://www.kaggle.com/datasets/benroshan/factors-affecting-campus-placement
- **Total Records:** 215 Students
- **Target Variable:** `status`

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📋 Project Workflow

```
Data Collection
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis (EDA)
      ↓
Feature Engineering
      ↓
Model Building
      ↓
Model Evaluation
      ↓
Placement Recommendations
```

---

## 🧹 Data Cleaning

- Removed `salary` column to prevent target leakage.
- Removed `sl_no` identifier column.
- Checked and handled missing values.
- Standardized categorical values.
- Verified percentage columns were within 0–100.

---

## 📊 Exploratory Data Analysis (EDA)

The following visualizations were created:

- ✅ Placement Rate by Specialisation
- ✅ Placement Rate by Work Experience
- ✅ SSC / HSC / Degree Score Distribution
- ✅ Correlation Heatmap
- ✅ MBA Percentage vs Placement
- ✅ Confusion Matrix

---

## ⚙️ Feature Engineering

- One-Hot Encoding of categorical variables
- Created `academic_average`
- Created `workex_flag`
- Encoded target variable (`Placed = 1`, `Not Placed = 0`)
- Standardized numerical features using `StandardScaler`

---

## 🤖 Machine Learning Model

**Algorithm Used:** Logistic Regression

---

## 📈 Model Evaluation

| Metric | Score |
|---------|-------|
|Accuracy:0.814   |
|Precision:0.893  |
|Recall:0.833     |
|F1 Score:0.862   |

> Replace the values above with your actual model results.

---

## 🔍 Top Predictors of Placement

According to the Logistic Regression coefficients, the most influential features include:

- Work Experience
- Academic Performance
- Degree Type

---

## 💡 Placement Improvement Recommendations

Based on the model findings:

- Gain internship or work experience before campus placements.
- Maintain consistently strong academic performance throughout SSC, HSC, and Degree.
- Improve aptitude, communication, resume writing, and interview skills through regular practice.

---

## 📁 Project Structure

```text
AIML-Project-RollNo-XXXXX/
│
├── dataset/
│   └── Placement_Data_Full_Class.csv
│
├── notebook/
│   └── Student_Placement_Prediction.ipynb
│
├── images/
│   ├── 01_placement_rate_by_specialisation.png
│   ├── 02_academic_score_distribution.png
│   ├── 03_correlation_heatmap.png
│   ├── 04_mba_vs_status.png
│   ├── 05_confusion_matrix.png
│   └── 06_feature_coefficients.png
│
└── README.md
```

---

## 📷 Project Screenshots

### Placement Rate by Specialisation

```md
![Placement by Specialisation](images/01_placement_rate_by_specialisation.png)
```

### Correlation Heatmap

```md
![Correlation Heatmap](images/03_correlation_heatmap.png)
```

> Make sure the image filenames match the files in your `images` folder.

---

## ✅ Results

The Logistic Regression model successfully predicts student placement status with good classification performance. The analysis indicates that work experience, academic performance, and degree type are among the strongest factors associated with placement outcomes. These insights can help placement cells identify students who may benefit from additional support before recruitment drives.

---

## 👨‍💻 Author

**Name:** *Dhiya harit*  
**Course:** Artificial Intelligence & Machine Learning

---

## ⭐ Acknowledgements

- Kaggle for providing the Campus Recruitment Dataset.
- Scikit-learn documentation for machine learning implementation.