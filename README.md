# 🚢 Titanic Dataset — Data Cleaning & Exploratory Data Analysis

## 📌 Project Overview

This project was completed as **Task 2** of the Data Science Internship at **SkillCraft Technology**.

The objective is to perform data cleaning and exploratory data analysis (EDA) on the Titanic passenger dataset, explore relationships between variables, and identify meaningful patterns and trends.

## 🎯 Objective

- Clean and prepare the Titanic dataset.
- Analyze missing values and duplicate records.
- Explore relationships between passenger characteristics and survival.
- Identify important patterns and trends using data visualization.

## 📊 Dataset

The Titanic dataset contains **891 passenger records** and **12 original variables**.

Important variables include:

- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

##  Data Cleaning

The following cleaning steps were performed:

- Missing `Age` values were replaced using the median age.
- Missing `Embarked` values were replaced using the mode.
- `Cabin` contained approximately 77% missing values, so a `CabinKnown` feature was created.
- The original `Cabin` column was removed after creating `CabinKnown`.
- Duplicate records were checked and none were found.
- A final missing-value check confirmed that the cleaned dataset contained no missing values.

## 📈 Exploratory Data Analysis

The analysis included:

1. Titanic Survival Distribution
2. Survival by Gender
3. Survival by Passenger Class
4. Age Distribution
5. Fare Distribution
6. Age Distribution by Survival Status
7. Passenger Distribution by Class and Gender
8. Survival Rate by Passenger Class and Gender
9. Correlation Heatmap

## 🔎 Key Findings

- The overall survival rate was **38.38%**.
- Female passengers had a survival rate of **74.20%**, compared with **18.89%** for male passengers.
- First-class passengers had a **62.96%** survival rate.
- Second-class passengers had a **47.28%** survival rate.
- Third-class passengers had a **24.24%** survival rate.
- Survivors paid a higher average fare (**48.40**) than non-survivors (**22.12**).
- The average age of survivors was **28.29 years**, compared with **30.03 years** for non-survivors.
- Gender and passenger class showed strong differences in survival outcomes.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 📂 Project Structure

```text
SCT_DS_2_Titanic_EDA
│
└── SCT_DS_2_Titanic_EDA.ipynb
📌 Conclusion

The exploratory analysis revealed clear differences in survival among Titanic passengers. Gender and passenger class were particularly important factors associated with survival. Data cleaning, statistical analysis, and visualization helped identify and communicate these patterns effectively.

🎓 Internship
SkillCraft Technology — Data Science Internship

Task 2: Data Cleaning & Exploratory Data Analysis
