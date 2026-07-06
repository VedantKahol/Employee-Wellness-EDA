# 🧠 Employee Wellness & Mental Health Analysis using Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)

## 📌 Project Overview

Mental health has become an increasingly important factor influencing employee productivity, job satisfaction, and organizational performance. This project performs an in-depth Exploratory Data Analysis (EDA) on an Employee Wellness dataset to identify workplace factors associated with employees seeking mental health treatment.

Rather than only visualizing the data, this project focuses on:

- Cleaning and preprocessing real-world survey data
- Engineering meaningful business KPIs
- Identifying relationships between workplace policies and treatment needs
- Discovering patterns affecting employee well-being
- Providing actionable business recommendations based on the analysis

The entire analysis has been performed using Python in Jupyter Notebook.

---

# 🎯 Problem Statement

> **Which workplace support gaps and stigma-related factors are most associated with employees reporting a need for mental health treatment?**

The objective is to identify the organizational, personal, and cultural factors that contribute to employees seeking mental health treatment and to provide recommendations that organizations can implement to improve workplace well-being.

---

# 📂 Dataset

The dataset contains employee survey responses related to:

- Demographic information
- Family history of mental illness
- Workplace support policies
- Employer benefits
- Leave accessibility
- Mental health consequences
- Work interference
- Mental health treatment status

Dataset File:

```
employee_wellness_dataset.csv
```

---

# 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 📋 Project Workflow

The project follows a structured data analysis pipeline.

## 1. Data Loading

- Imported dataset
- Inspected dimensions
- Checked datatypes
- Generated descriptive statistics

---

## 2. Data Cleaning & Preprocessing

Several preprocessing steps were performed to improve data quality.

### ✔ Removed irrelevant columns

- Serial Number
- Comments

### ✔ Timestamp Processing

Converted timestamps into:

- Submission Date
- Submission Time
- Submission Hour

### ✔ Age Cleaning

- Removed unrealistic age outliers
- Preserved valid observations

### ✔ Corrected Data Entry Errors

Fixed incorrectly formatted employee count values caused by Excel auto-formatting.

### ✔ Gender Standardization

Reduced 45+ inconsistent gender entries into:

- Male
- Female
- Other

### ✔ Missing Value Handling

Handled missing values in important columns such as:

- self_employed
- work_interfere

### ✔ Text Standardization

- Lowercasing
- Removed extra spaces
- Standardized categorical values

### ✔ Duplicate Verification

Checked for duplicate records and ensured dataset consistency.

---

# 📊 Feature Engineering

To obtain more meaningful insights, several business-oriented KPIs were created.

## Employer Support Index

Measures how well an organization supports employee mental health.

---

## Workplace Interference Score

Measures the extent to which mental health affects work productivity.

---

## Stigma Index

Measures fear associated with discussing mental health in the workplace.

---

## Disclosure Comfort Score

Represents employee comfort in discussing mental health with:

- Coworkers
- Supervisors

---

## Leave Accessibility Score

Measures how easy employees perceive it is to take mental health leave.

---

## Family Risk Flag

Indicates whether an employee has a family history of mental illness.

---

## Interview Stigma Gap

Measures the difference between willingness to discuss:

- Physical health
- Mental health

during interviews.

---

# 📈 Exploratory Data Analysis

The notebook performs analysis at multiple levels.

## Univariate Analysis

Visualizations include:

- Bar Charts
- Histograms
- KDE Plots

Purpose:

- Understand feature distributions
- Detect imbalance
- Identify outliers

### 📉 Histogram

![Histogram](images/histogram.png)

---

### 📊 KDE Plot

![KDE Plot](images/kde_plot.png)

---

### 📦 Box Plot

![Box Plot](images/box_plot.png)

---

## Bivariate Analysis

Relationships between treatment status and:

- Employer support
- Family history
- Work interference
- Mental health benefits
- Leave accessibility
- Workplace consequences
- Stigma indicators

Visualizations:

- Grouped Bar Charts
- Comparative Plots

### 📊 Stacked Bar Plot

![Stacked Bar Plot](images/stacked_bar_plot.png)

---

## Multivariate Analysis

Performed using:

- Correlation Heatmaps
- Pair Plots

to understand relationships among engineered KPIs.

### 🔥 Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

---

### 📈 Pair Plot

![Pair Plot](images/pair_plot.png)

---

## Additional Visualizations

The project also includes:

- Violin Plots
- Stacked Bar Charts
- Heatmaps
- KDE Distributions

for deeper pattern analysis.

---
# 🔍 Key Insights

Some important findings include:

- Employees with a family history of mental illness are significantly more likely to seek treatment.
- Poor employer support is associated with higher treatment rates.
- Higher workplace interference strongly correlates with treatment need.
- Workplace stigma discourages employees from openly discussing mental health.
- Employees who are uncomfortable discussing mental health also tend to report lower employer support.
- Difficulty in taking mental health leave is associated with increased treatment need.
- Fear of workplace consequences negatively affects openness regarding mental health.

---

# 💼 Business Recommendations

Based on the analysis, organizations should:

- Improve employer mental health support programs.
- Increase awareness regarding available mental health benefits.
- Simplify mental health leave procedures.
- Promote open discussions around mental health.
- Reduce workplace stigma through training and awareness initiatives.
- Encourage managers to support employee well-being.
- Provide confidential counseling resources.

---

# 📌 Project Structure

```
Employee-Wellness-EDA
│
├── images/
│   ├── correlation_heatmap.png
│   ├── pair_plot.png
│   ├── kde_plot.png
│   ├── histogram.png
│   ├── box_plot.png
│   └── stacked_bar_plot.png
│
├── Employee_Wellness_Analysis.ipynb
├── employee_wellness_dataset.csv
├── requirements.txt
├── README.md
└── .gitignore
```

---

# ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/VedantKahol/Employee-Wellness-EDA.git
```

Move into the project folder:

```bash
cd Employee-Wellness-EDA
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Employee_Wellness_Analysis.ipynb
```

Run all cells sequentially.

---

# 📌 Limitations

- The dataset is survey-based and depends on self-reported responses.
- The analysis identifies associations rather than causal relationships.
- The survey represents a limited population and time period.
- Some engineered metrics are based on scoring assumptions for analytical purposes.

---

# 🔮 Future Improvements

Potential enhancements include:

- Build an interactive dashboard using Streamlit
- Apply Machine Learning models for treatment prediction
- Perform advanced feature engineering
- Deploy the project as an interactive web application
- Integrate real-time data sources for continuous analysis

---

# 👨‍💻 Author

**Vedant Kahol**

B.Tech Electronics & Communication Engineering  
Jaypee Institute of Information Technology (JIIT), Noida

**GitHub:** https://github.com/VedantKahol

---

# ⭐ If you found this project useful, consider giving it a star!

If you found this repository helpful or learned something from it, please consider ⭐ starring the repository. It helps support the project and makes it easier for others to discover it.

Thank you for visiting!