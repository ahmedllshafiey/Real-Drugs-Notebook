# Drugs Improvement Analysis

## 📌 Overview

This project analyzes a Kaggle dataset containing information about drugs, patient demographics, treatment details, side effects, and treatment outcomes. The primary goal is to understand how different factors influence the **Improvement Score**, which represents the efficacy of a drug treatment.

---

## 📊 Dataset Description

The dataset consists of **1,000 patient records** with **8 features**, combining demographic, clinical, and treatment-related information.

- **Rows:** 1,000
- **Columns:** 8
- **Memory Usage:** ~37.6 KB

---

## 🧾 Data Schema

| Column Name                 | Description                                     | Data Type  |
| :-------------------------- | :---------------------------------------------- | :--------- |
| **Age**                     | Age of the patient                              | `int64`    |
| **Gender**                  | Gender of the patient                           | `category` |
| **Condition**               | Medical condition being treated                 | `category` |
| **Drug_Name**               | Name of the drug administered                   | `category` |
| **Dosage_mg**               | Drug dosage in milligrams                       | `int64`    |
| **Treatment_Duration_days** | Duration of treatment in days                   | `int64`    |
| **Side_Effects**            | Reported side effects                           | `category` |
| **Improvement_Score**       | Numerical score representing treatment efficacy | `float64`  |

---

## 🎯 Objective

The analysis focuses on:

- **Evaluating drug effectiveness** using the Improvement Score.
- **Understanding impacts** of dosage and treatment duration on outcomes.
- **Identifying patterns** across age, gender, and medical conditions.
- **Examining relationships** between side effects and improvement.

---

## 🛠️ Technologies Used

- **Python**
- **Pandas & NumPy**
- **Matplotlib / Seaborn** (for visualization)
- **Jupyter Notebook** (for analysis)

---

## 📈 Potential Analyses

1.  **Descriptive Statistics**: Summary of improvement scores across the entire population.
2.  **Efficacy Comparison**: Evaluating performance across different drugs and medical conditions.
3.  **Dose-Response**: Analyzing how dosage levels and treatment duration affect clinical outcomes.
4.  **Safety Trends**: Correlating reported side effects with overall improvement.
5.  **Demographic Outcomes**: Determining if age or gender influences drug effectiveness.

---

## 📂 Data Source

The dataset was obtained from **Kaggle** and is used here for educational and analytical purposes.

---

## 🚀 Future Work

- **Predictive Modeling**: Using machine learning to forecast improvement scores based on patient profiles.
- **Recommendation System**: Developing logic to suggest drugs based on similar patient demographics and conditions.
- **Advanced Statistics**: Applying hypothesis testing to determine the significance of treatment duration versus dosage.
