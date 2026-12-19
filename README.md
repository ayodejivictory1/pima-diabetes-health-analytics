# Pima Indians Diabetes Predictive Analytics & Health Dashboard

## Overview
This project cleans, transforms, and analyzes clinical health records from the **NIDDK Pima Indians Diabetes dataset** (women aged 21+) in Power BI. The goal is to uncover metabolic patterns, assess demographic risk concentration, engineer predictive features, and establish a structured foundation for downstream machine learning modeling.

## Project Objectives
1. **Demographic Risk Assessment:** Evaluate diabetes risk concentration across age tiers.
2. **Metabolic Marker Investigation:** Examine BMI, insulin, and glucose levels and their correlation with diabetes risk.
3. **Executive Clinical Reporting:** Build a clean, interactive Power BI dashboard (`Filters` for `Outcome`, `Age Group`, `BMI`, and `Pregnancies`) to support clinical decision-making.

## Dataset & Features Tracked
- **Source:** National Institutes of Diabetes, Digestive, and Kidney Diseases (NIDDK) — Pima Indians Women (Aged 21+)
- **Target Variable:** `Outcome` (`1` = Positive Diabetes Diagnosis, `0` = Negative)
- **Demographic / Physiological:** `Age`, `Pregnancies`, `BMI`
- **Biochemical / Clinical:** `Glucose`, `Blood Pressure`, `Skin Thickness`, `Insulin`, `Diabetes Pedigree Function`

## Data Cleaning & DAX Transformation
- **Missing Values:** Replaced raw zero-placeholders with explicit null values where appropriate to maintain mathematical integrity.
- **Feature Engineering (DAX):**
  - Grouped patients into **Age Groups** (e.g., `20–29`, `30–39`, `40–49`, `50–59`, `60+`).
  - Categorized **Pregnancy Groups** into clean tiers.
  - Created a **Diabetes Risk** text label (`High Risk (Diabetic)` vs. `Lower Risk (Non-Diabetic)`).

## Headline KPIs (Dashboard Snapshot)
- **Total Patients:** 768
- **Total Diabetic Cases:** 268 (34.90% prevalence rate; 500 / 65.1% lower-risk/non-diabetic on the overview visual)
- **Average Glucose Level:** 99.31
- **Average BMI:** 32.6 (High Risk / Diabetic) vs. 28.4 (Lower Risk / Non-Diabetic)
- **Average Insulin:** 140.36 (High Risk / Diabetic) vs. 88.56 (Lower Risk / Non-Diabetic)

## Key Insights
- **Adiposity Impact:** Higher BMI strongly aligns with elevated metabolic risk and diabetes outcomes.
- **Insulin Resistance:** Higher average insulin levels in the diabetic group reflect compensatory hyperinsulinemia / metabolic strain.
- **Demographic Shift:** Case counts and risk concentration shift across age brackets as patients move past younger age tiers.

## Recommendations & Next Steps
- **Targeted Screening:** Prioritize regular glycemic and BMI tracking for higher-risk age and clinical segments.
- **Machine Learning Deployment:** Use the prepared dataset to train and evaluate classification models (e.g., Logistic Regression, Random Forest).
- **Operational Expansion:** Expand the report for ongoing clinical monitoring and validation.

## Tools Used
- Microsoft Power BI (Power Query, DAX, Interactive Dashboard)
- Microsoft PowerPoint (Project presentation deck)
-
