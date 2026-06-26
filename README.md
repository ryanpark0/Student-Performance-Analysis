# Student Performance Analysis: Parental Education, Support, and Academic Outcomes

**Course:** PSTAT 100 — Data Science Concepts and Analysis, UC Santa Barbara  
**Authors:** Adaly Prieto, Chinyee Nah, Gerald Ayers, Arnav Rathnam, Ryan Park

---

## Overview

This project investigates what factors influence students' academic performance and their desire to pursue higher education. Using the [Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance) (UCI Machine Learning Repository), we apply hypothesis testing and linear regression to explore the relationships between parental education, school support, family support, free time, and student grades.

---

## Research Questions & Hypotheses

**Hypothesis 1:** Does parental education level (mother's and father's) significantly affect a student's desire to pursue higher education?

**Hypotheses 2 & 3:** Do free time, school support, and family support have a significant effect on student grades (G1, G2, G3)?

---

## Methods

- **T-tests** to compare parental education levels between students who do and do not want to pursue higher education
- **Linear Regression** to model the effect of free time, school support, and family support on first, second, and final period grades
- **Visualizations** using `ggplot2` (boxplots) to illustrate key relationships

---

## Key Findings

- Both mother's and father's education levels have a **statistically significant** effect on a student's desire to pursue higher education (p < 0.05 for both).
- Father's education showed a stronger effect (lower p-value) than mother's education.
- Free time, family support, and school support collectively explain **less than 5%** of the variation in student grades (R² < 0.05 across all models), suggesting these factors alone are poor predictors of academic performance.
- Students receiving extra school support tended to have **lower average grades**, likely because support is provided reactively to struggling students.

---

## Files

| File | Description |
|------|-------------|
| `FinalProjectStep3.qmd` | Quarto source file with all analysis and code |
| `FinalProjectStep3.pdf` | Rendered PDF report |

---

## Tools & Libraries

- **Language:** R
- **Libraries:** `dplyr`, `ggplot2`
- **Data:** `student-mat.csv` (Portuguese math class student data)
