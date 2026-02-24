# Dark Kitchen Feasibility & Consumer Behavior Study (ML-Based Analysis)

## Project Overview

This project evaluates the feasibility of delivery-oriented food business models using consumer survey data. Through exploratory data analysis and machine learning techniques, the study identifies key consumer segments and analyzes the main factors influencing purchase intention and delivery adoption behavior.

The objective is not to assess a specific brand, but to build a generalizable data-driven framework for evaluating food delivery business opportunities.

---

## Business Motivation

The rapid growth of delivery platforms has transformed the food industry. Entrepreneurs and investors must determine whether a delivery-first model (e.g., dark kitchen) is more viable than a traditional dine-in format.

This project answers the following core question:

> Can consumer behavior data be used to assess the feasibility of delivery-focused business models and identify the most promising target segments?

---

## Dataset Description

The dataset consists of structured survey responses (n = 55) capturing:

- Age group
- Frequency of fast-food consumption
- Monthly spending behavior
- Delivery app usage frequency
- Taste preferences
- Openness to trying new food concepts
- Purchase intention toward a new concept

The dataset is small but suitable for exploratory analysis and interpretable machine learning modeling.

---

## Key Research Questions

1. What are the dominant consumption patterns in the surveyed market?
2. Are there identifiable consumer segments based on behavior?
3. What factors significantly influence high purchase intention?
4. Does the data support a delivery-focused (dark kitchen) model over a traditional restaurant format?

---

## Methodology

The project follows a structured analytical workflow:

### 1. Business Understanding
Problem definition and hypothesis formulation.

### 2. Data Cleaning & Preprocessing
- Handling categorical variables
- Encoding and feature engineering
- Data transformation and scaling

### 3. Exploratory Data Analysis (EDA)
- Distribution analysis
- Cross-variable comparisons
- Identification of behavioral patterns

### 4. Consumer Segmentation (Unsupervised Learning)
- One-hot encoding
- Feature scaling
- K-Means clustering
- Cluster interpretation and strategic profiling

### 5. Purchase Intention Modeling (Supervised Learning)
- Target variable: High Purchase Intention (binary)
- Logistic Regression (interpretability-focused)
- Feature importance analysis
- Model evaluation metrics

### 6. Business Recommendation
Integration of analytical findings into actionable strategic insights.

---

## Repository Structure

dark-kitchen-feasibility-ml-study/
│
├── data/
│ ├── raw/
│ └── processed/
│
├── notebooks/
│ ├── 01_business_understanding.ipynb
│ ├── 02_data_cleaning_and_preprocessing.ipynb
│ ├── 03_exploratory_analysis.ipynb
│ ├── 04_consumer_segmentation.ipynb
│ ├── 05_purchase_intention_model.ipynb
│ └── 06_business_recommendation.ipynb
│
├── reports/
├── assets/
├── requirements.txt
└── README.md

---

## 🛠 Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📈 Expected Contributions

This project demonstrates:

- Structured problem formulation
- Data preprocessing for real-world categorical datasets
- Application of unsupervised and supervised ML techniques
- Translation of analytical results into strategic business decisions
- Professional project organization and documentation

---

## ⚠ Limitations

- Small sample size (n=55)
- Self-reported survey responses
- Results are exploratory and illustrative

---

## Key Findings

- High purchase intention is associated with preference for spicy flavors.
- Weekend consumption is more common among high-intention consumers.
- Openness to new food positively correlates with willingness to try innovative concepts.
- Consumers with lower monthly spending show lower purchase intention.
- Taste preference (salty) is negatively associated with high purchase intention.

## 📌 Author

Enrique Vázquez  
Aspiring Data Science & Business Analytics Professional

