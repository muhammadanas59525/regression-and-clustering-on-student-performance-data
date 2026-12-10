# Regression and Clustering on Student Performance Data

## Overview
This project applies **supervised regression** and **unsupervised clustering** techniques to a real-world student performance dataset (500 students). The goal is to predict overall student scores from behavioral/demographic features and discover hidden student segments.

---

### Dataset
**Student Performance** — contains 500 records with features including:
- Demographics: age, gender, school_type, parent_education
- Study habits: study_hours, attendance_percentage, study_method
- Access & engagement: internet_access, travel_time, extra_activities
- Outcomes: math_score, science_score, english_score, overall_score, final_grade

---

### Task 1: Regression (Predicting `overall_score`)

**Models compared:**
- **Linear Regression** — interpretable baseline
- **Random Forest Regressor** — non-linear ensemble model

**Evaluation metrics:**
- RMSE (Root Mean Squared Error)
- R² Score (coefficient of determination)

**Data leakage prevention:** Individual subject scores (`math_score`, `science_score`, `english_score`) were excluded since `overall_score` is derived from them. Only behavioral/demographic features were used as predictors.

**Key findings:**
- `study_hours` is by far the strongest predictor
- `attendance_percentage` is the second most important feature
- Linear Regression performed better than Random Forest on this dataset

---

### Task 2: Clustering (K-Means)

**Features used:** `study_hours`, `attendance_percentage`, `overall_score`

**Elbow method** determined the optimal number of clusters.

**Cluster interpretation:**
| Cluster | Label | Characteristics |
|---------|-------|----------------|
| 0 | Average Performers | Moderate study/attendance/scores |
| 1 | High Achievers | High study hours, attendance & scores |
| 2 | At-Risk Students | Low effort, low engagement, low scores |

---

### Repository Contents
```
├── src/
│   └── aiml.ipynb              # Main Jupyter notebook with full analysis
├── docs/
│   └── Student_Performance.csv # Dataset
└── README.md                   # This file
```

### How to Run
1. Ensure Python 3.8+ is installed with required packages:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Launch the notebook:
   ```
   jupyter notebook src/aiml.ipynb
   ```
3. Run all cells sequentially.

### Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

---

**Author:** [Muhammad Anas]