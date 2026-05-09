# Customer Intelligence & Revenue Optimization System

## Overview
This project focuses on analyzing customer purchasing behavior and identifying high-value customers using data analytics, machine learning, and interactive dashboarding.

The goal of the project is to help businesses better understand their customers, improve retention strategies, and make data-driven decisions to optimize revenue growth.

---

## Business Problem
Businesses often struggle to identify:
- Which customers contribute the most revenue
- Which customers are likely to become high-value customers
- Which customer groups require retention strategies

This project addresses those challenges using customer segmentation, behavioral analysis, and predictive modeling.

---

## Project Workflow

### 1. Data Cleaning & Preparation
- Removed missing values and invalid transactions
- Filtered negative quantities and prices
- Created revenue-related features for analysis

### 2. Exploratory Data Analysis (EDA)
Performed analysis to identify:
- Revenue trends
- Customer purchasing patterns
- Top customer segments
- Spending behavior

### 3. RFM Customer Segmentation
Used RFM (Recency, Frequency, Monetary) analysis to classify customers into segments such as:
- VIP Customers
- Loyal Customers
- Regular Customers
- At Risk Customers

### 4. Machine Learning
Built classification models to predict high-value customers.

#### Models Used
- Logistic Regression
- Random Forest Classifier

#### Final Model Performance
| Model | Accuracy |
|-------|-----------|
| Logistic Regression | ~79.6% |
| Random Forest | ~78.1% |

---

## Tools & Technologies
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Power BI

---

## Dataset
Due to file size limitations, the original dataset is not included in this repository.

Dataset source:
https://www.kaggle.com/datasets/carrie1/ecommerce-data

---

## Dashboard Preview

![Dashboard](dashboard_screenshot.png)

---

## Key Insights
- VIP customers contribute the highest share of revenue
- Purchase frequency is the strongest indicator of customer value
- Most customers belong to the regular customer segment
- A small percentage of customers generate a large portion of total revenue
- Customer segmentation helps businesses create targeted marketing strategies

---

## Business Impact
This project demonstrates how analytics and machine learning can help businesses:
- Improve customer retention
- Identify high-value customers
- Optimize marketing strategies
- Support data-driven decision-making

---

## Project Files
- `Customer_Intelligence_&_Revenue_Optimization_System.ipynb` → Data analysis and machine learning workflow
- `rfm_analysis.csv` → Processed customer segmentation dataset
- `Customer_Intelligence_Dashboard.pbix` → Interactive Power BI dashboard
- `dashboard_screenshot.png` → Dashboard preview image

---

## Author
Abdul Basith M T
