#### Customer Segmentation and Revenue Optimization Using K-Means

## 1. Project Overview

This project focuses on customer segmentation using Machine Learning techniques, particularly K-Means clustering, to identify behavioral patterns among telecommunications customers and explore potential revenue optimization opportunities.

The project was developed as an individual Data Science project for the GCI World 2026 final assignment.

## 2. Problem Statement

Telecommunications companies serve customers with different usage behaviors and service needs. Understanding these differences can help identify meaningful customer segments and support more targeted business strategies.

The objective of this project is to group customers based on their usage patterns and derive actionable business insights.

## 3. Dataset

- Approximately 100,000 customers.
- Two merged tables.
- 100 features.

The dataset contains customer-related information used to explore usage behavior and identify distinct customer segments.

## 4. Project Objectives

- Explore and understand customer usage patterns.
- Perform data cleaning and preprocessing.
- Apply K-Means clustering to identify customer segments.
- Compare different clustering configurations.
- Interpret customer behavior and propose segment-specific business strategies.

## 5. Methodology

The project follows these main steps:

1. Data Preparation: Merged the available tables and prepared the dataset for analysis.
2. Missing Value Treatment: Applied median imputation.
3. Outlier Treatment: Applied 1st and 99th percentile capping.
4. Feature Scaling: Used RobustScaler.
5. Feature Selection: Conducted correlation analysis to reduce five usage-related features to three.
6. Clustering: Implemented K-Means using Scikit-learn.
7. Model Comparison: Evaluated 5-feature and 3-feature configurations across K values from 2 to 7.
8. Segment Profiling: Analyzed the resulting customer groups based on voice usage and roaming behavior.

## 6. Technologies and Tools

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

Machine Learning Algorithm: K-Means Clustering

## 7. Results and Business Insights

The final analysis selected K = 4 as the best balance between cluster separation and business interpretability.

Four customer segments were identified and profiled based on voice usage and roaming behavior.

Based on these behavioral patterns, segment-specific commercial strategies were proposed, along with a pilot-testing plan using control-group KPIs to evaluate their potential effectiveness.

## 8. Repository Structure

Customer-Segmentation-KMeans/
│
├── HadilMekcem23.ipynb
├── HadilMekcem23.pdf
├── README.md
└── .gitignore

### Author

Hadil Mekcem

Computer Science Student | Data Science & Machine Learning Enthusiast

GitHub: https://github.com/hadilmekcem
