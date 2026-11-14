# 📊 ENEM Data Analysis (2022–2024)

This project presents an exploratory and statistical analysis of data from the **Brazilian National High School Examination (ENEM)** for the 2022, 2023, and 2024 editions. Using the R programming language, the project investigates score distributions, relationships between subject areas, socioeconomic factors associated with student performance, and spatial patterns across Brazilian municipalities.

The analysis was developed as part of a university project and demonstrates the application of statistical methods to large-scale educational datasets.

---

## Objectives

- Analyze the distribution of ENEM scores across multiple editions.
- Investigate correlations between different knowledge areas.
- Identify socioeconomic and school-related factors associated with student performance.
- Develop a multiple linear regression model to explain students' final scores.
- Perform spatial analysis to identify regional patterns in educational performance.

---

## Dataset

The project uses the official ENEM microdata published by the **National Institute for Educational Studies and Research (INEP)**, covering the 2022, 2023, and 2024 examinations.

The dataset includes information such as:

- Student scores
- Socioeconomic questionnaire responses
- School characteristics
- Geographic information
- Municipality and state identifiers

---

## Methodology

The analysis was carried out using the R programming language and includes:

- Data cleaning and preprocessing
- Descriptive statistics
- Histograms and boxplots
- QQ-plots for normality assessment
- Pearson correlation analysis
- Correlation matrix visualization
- Multiple Linear Regression
- ANOVA
- Variable Importance (VIP)
- Spatial autocorrelation (Global Moran's I)
- Geographic visualization of municipal average scores

The project also uses random sampling for visualization when plotting millions of observations.

---

## Technologies

- R
- Tidyverse
- ggplot2
- geobr
- sf
- corrplot
- vip

---

## Repository Structure

```
ENEM-Data-Analysis/
│
├── Relatório_trabalho.pdf
|
├── Código_análise.R
│
└── README.md
```

---

## Main Analyses

### Distribution of Scores

- Histogram analysis
- Boxplots
- QQ-plots
- Gaussian curve fitting

The score distributions for all analyzed editions closely follow a normal distribution, supporting the use of classical statistical methods. 

<img width="2400" height="1800" alt="distribuição_2024" src="https://github.com/user-attachments/assets/4fc2feac-e63a-48c2-a86a-c069acbbd7f9" />

---

### Correlation Analysis

Pearson's correlation coefficient was calculated to investigate relationships among the five ENEM subject areas.

The strongest correlation was observed between:

- Languages
- Human Sciences

while Natural Sciences and Essay scores showed the weakest linear relationship. 

<img width="2400" height="1800" alt="correlacao_por_areas_2024" src="https://github.com/user-attachments/assets/a3e00b6f-5a02-49f5-ae2d-520acd8affd3" />

---

### Multiple Linear Regression

A multiple linear regression model was developed to evaluate how socioeconomic and school-related variables influence students' final scores.

The analysis identified school administrative category and geographic location as the variables with the greatest explanatory power. 

<img width="1146" height="688" alt="resultado_regre_vip" src="https://github.com/user-attachments/assets/3779cd73-c90b-46c9-93e4-69b72d0b4397" />

---

### Spatial Analysis

Spatial statistics were applied using Global Moran's I to investigate regional clustering of average municipal scores.

Results indicate significant positive spatial autocorrelation, suggesting that municipalities with higher average scores tend to be geographically close to one another.

<img width="2400" height="1800" alt="distribuição_mapa_2024" src="https://github.com/user-attachments/assets/7daf0932-ab08-4914-a5fc-d3aaf3d32161" />

---

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Linear Regression
- Correlation Analysis
- ANOVA
- Spatial Statistics
- Data Visualization
- Geographic Data Analysis
- R Programming

---

## Key Results

- Score distributions were approximately normal across all analyzed editions.
- Strong positive correlations were identified among several knowledge areas.
- Educational and geographic variables were significant predictors of student performance.
- Spatial clustering revealed persistent regional inequalities in educational outcomes. 

---

## References

- INEP — ENEM Microdata
- Wasserman, L. (2003). *All of Statistics: A Concise Course in Statistical Inference.*
- Scalon, J. D. (2024). *Análise de Dados Espaciais com Aplicações em R.*

---

## Author

**Nicolas Paiva**

Bachelor of Physics — University of São Paulo (USP)
