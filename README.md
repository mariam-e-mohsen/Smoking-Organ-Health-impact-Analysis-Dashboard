# Smoking-Organ-Health-impact-Analysis-Dashboard
 Smoking &amp; Organ Health Impact Analysis Dashboard  Analyzed a dataset of 2,500 patients to uncover the relationship between smoking habits and organ damage — and the findings were surprising! 

# 🩺 Smoking & Organ Health Impact Analysis Dashboard
## 📌 Project Overview

This project explores the relationship between **smoking habits** and **organ health conditions** across a dataset of **2,500 patients**. The goal is to identify key risk factors contributing to organ damage, providing actionable insights for healthcare professionals and researchers.

Built using **SQL Server (SSMS)** for data querying and **Power BI** for interactive visualization, this project represents a full end-to-end healthcare data analysis workflow.

***

## 🎯 Objectives

- Analyze the distribution of smoking status among patients
- Identify which organs are most frequently damaged
- Compare organ damage rates across different smoking statuses, age groups, and genders
- Explore the role of secondary factors (Blood Pressure Risk, Alcohol Consumption, Cholesterol, BMI) in organ damage
- Present findings in a clear, interactive Power BI dashboard

***

## 📂 Dataset

| Field | Description |
|---|---|
| `Patient_ID` | Unique patient identifier |
| `Age` | Patient age |
| `Gender` | Male / Female |
| `Smoking_Status` | Never / Current / Former |
| `Years_of_Smoking` | Number of years the patient has smoked |
| `Cigarettes_Per_Day` | Average daily cigarette consumption |
| `BMI` | Body Mass Index |
| `Cholesterol_Level` | Blood cholesterol level (mg/dL) |
| `BP_Risk` | Blood pressure risk category (Low / Normal / High) |
| `Alcohol_Consumption` | Low / Moderate / High |
| `Family_History_Risk` | Yes / No |
| `Organ` | Affected organ (Liver, Heart, Kidney, Lungs, Human Body) |
| `Organ_Condition` | Healthy / Damaged |

**Dataset Size:** 2,500 rows · 13 columns

***

## 🔑 Key Insights

### 1. 🫁 Liver is the Most Damaged Organ
With **207 damaged cases**, the Liver ranks first among all organs, followed by Heart (193), Kidney (174), Lungs (168), and Human Body (155).

### 2. 😮 Never-Smokers Have the Highest Damage Rate
Contrary to expectation, **Never-smokers showed the highest organ damage rate at 37.1%**, compared to Current (34.9%) and Former smokers (34.9%). This indicates that organ damage is **multifactorial** and cannot be attributed to smoking alone.

### 3. 👶 Patients Under 30 Are Most at Risk
The **under-30 age group** recorded the highest damage rate at **39.7%**, a surprising finding that warrants further clinical investigation into early-onset conditions.

### 4. ⚖️ Gender Shows Minimal Difference
Female patients: **36.5%** damage rate vs. Male patients: **35.3%** — indicating that gender is not a strong standalone predictor of organ damage in this dataset.

### 5. 💊 Average Cholesterol is Above Healthy Threshold
The average cholesterol level across all patients is **207.69 mg/dL** — slightly above the recommended 200 mg/dL threshold — suggesting a widespread metabolic risk factor.

### 6. 📊 Average BMI Indicates Overweight Range
The average BMI of **29.62** places the patient population in the **overweight category** (BMI 25–29.9), which is a known risk factor for multiple organ conditions.

### 7. 🚬 Alcohol Consumption Amplifies Risk
Patients with **High alcohol consumption** showed elevated organ damage regardless of smoking status, reinforcing the importance of compound lifestyle risk factor screening.

***

## 📊 Dashboard Visuals

| Visual | Description |
|---|---|
| **Gauge Chart** | Average BMI vs. Maximum Allowed BMI (50) |
| **Horizontal Bar** | Smoking Status by Alcohol Consumption & Organ Condition |
| **Horizontal Bar** | Smoking Status by Blood Pressure Risk |
| **Clustered Bar + Line** | Organ Damage vs. Healthy Count by Organ Type |
| **Donut Chart** | Patient Count by Smoking Status |
| **Donut Chart** | Patient Distribution by Gender |
| **KPI Cards** | Average BMI · AVG Years of Smoking · AVG Cholesterol Level |

***

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **SQL Server (SSMS)** | Data storage, querying, and exploration |
| **Power BI Desktop** | Dashboard design and interactive visualization |
| **DAX** | Custom measures (counts, averages, ratios) |
| **Power Query** | Data transformation and loading |

***


## 🏥 Healthcare Implications

This analysis demonstrates that **organ damage cannot be predicted by smoking status alone**. A comprehensive risk assessment should include:

- Age group (especially early screening for patients under 30)
- Blood pressure monitoring
- Alcohol consumption habits
- Cholesterol and BMI tracking
- Family history screening

Early, multi-factor screening programs could significantly improve early detection rates across all patient groups — including non-smokers.

***

## 👩‍💻 Author

**Mariam Mohsen**
Clinical Pharmacist · Therapeutic Nutrition Diploma
Aspiring Healthcare Data Analyst

[

***

## 📁 Repository Structure

```
📦 Smoking-Organ-Health-Analysis
 ┣ 📊 smoking.csv               ← Raw dataset
 ┣ 📄 README.md                 ← Project documentation
 ┣ 📁 PowerBI/                  ← Power BI report files (.pbir)
 ┗ 🖼️ dashboard-preview.jpg    ← Dashboard screenshot
```

***

*This project is part of a portfolio in Healthcare Data Analytics.*
