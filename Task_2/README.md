# Task 2 - Customer Booking Prediction

---

## 📖 Project Overview

This project is the second task of the **British Airways Data Science Job Simulation** hosted on **Forage**.

The objective was to develop a machine learning model capable of predicting whether a customer would complete a flight booking based on historical customer booking data. The project demonstrates an end-to-end machine learning workflow, from understanding the business problem and preparing the data to training, evaluating, and interpreting a predictive model.

---

# 🎯 Business Problem

In today's competitive airline industry, customers make booking decisions long before they arrive at the airport. Understanding customer purchasing behavior allows airlines to proactively target potential customers with personalized offers and marketing strategies.

British Airways wanted to answer the following business question:

> **Can historical customer booking data be used to predict whether a customer will complete a booking?**

Accurate predictions can help improve marketing campaigns, customer engagement, and revenue generation.

---

# 📌 Project Objective

The primary objectives of this project were to:

- Explore and understand the customer booking dataset.
- Prepare the data for machine learning.
- Train a predictive classification model.
- Evaluate the model's performance.
- Identify the factors that most influence customer booking decisions.
- Present business insights in a clear and understandable format.

---

# 📂 Dataset Description

The dataset contains historical customer booking information.

Each row represents a single customer booking request and includes various travel and booking-related attributes.

### Dataset Summary

- Original Records: **50,000**
- Features: **14**
- Duplicate Records Removed: **719**
- Final Dataset Size: **49,281**

---

## Features Included

### Customer Information

- Number of Passengers
- Booking Origin

### Booking Details

- Sales Channel
- Trip Type
- Purchase Lead
- Length of Stay

### Flight Information

- Flight Hour
- Flight Day
- Route
- Flight Duration

### Additional Services

- Wants Extra Baggage
- Wants Preferred Seat
- Wants In-Flight Meals

### Target Variable

- Booking Complete
    - **1 → Booking Completed**
    - **0 → Booking Not Completed**

---

# 🔍 Data Understanding

Before building the model, the dataset was explored to understand its structure and quality.

The following checks were performed:

- Dataset dimensions
- Data types
- Missing values
- Duplicate records
- Statistical summary
- Target variable distribution

### Findings

- No missing values were present.
- Duplicate records were identified and removed.
- The dataset was imbalanced:
  - Approximately **85%** of customers did not complete a booking.
  - Approximately **15%** completed a booking.

---

# 🧹 Data Cleaning

Data cleaning involved:

- Removing duplicate records.
- Verifying data consistency.
- Ensuring all features were ready for preprocessing.

No missing values required treatment.

---

# 📊 Exploratory Data Analysis (EDA)

Several visualizations were created to better understand customer behavior and feature relationships.

The analysis included:

- Booking Completion Distribution
- Trip Type vs Booking Completion
- Sales Channel Analysis
- Extra Baggage Preference
- Preferred Seat Selection
- In-Flight Meals Preference
- Numerical Feature Distributions
- Correlation Heatmap

EDA helped identify patterns that could influence booking behavior and provided valuable business insights before model development.

---

# ⚙️ Data Preprocessing

Machine learning algorithms require numerical input.

The following preprocessing steps were performed:

### Feature and Target Separation

The dataset was divided into:

- Features (**X**)
- Target (**y**)

---

### Categorical Encoding

Categorical variables were converted into numerical format using **One-Hot Encoding**.

After encoding:

- Total Features increased from **14** to **918**.

---

### Train-Test Split

The dataset was divided into:

- **80% Training Data**
- **20% Testing Data**

A stratified split was used to preserve the class distribution in both datasets.

---

# 🤖 Machine Learning Model

A **Random Forest Classifier** from Scikit-learn was selected for this project.

### Why Random Forest?

- Handles both numerical and categorical features effectively.
- Reduces overfitting through ensemble learning.
- Provides feature importance scores.
- Performs well on structured tabular datasets.
- Easy to interpret for business analysis.

---

# 📈 Model Training

The Random Forest model was trained using the training dataset.

After learning patterns from historical customer behavior, the model was used to predict booking completion on unseen test data.

---

# 📊 Model Evaluation

Model performance was evaluated using multiple classification metrics.

### Metrics Used

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Results

- **Accuracy:** 84.64%
- Average Cross Validation Accuracy: **71.74%**

The model achieved good overall accuracy but showed lower recall for customers who completed bookings due to class imbalance within the dataset.

---

# 🔁 Cross Validation

To assess the model's generalization capability, **5-Fold Cross Validation** was performed.

Rather than evaluating the model on a single train-test split, cross validation repeatedly trained and tested the model on different subsets of the data.

This provides a more reliable estimate of real-world performance.

---

# 📌 Feature Importance

One of the key advantages of Random Forest is its ability to measure feature importance.

The model identified the following variables as the strongest predictors of booking completion:

- Purchase Lead
- Flight Hour
- Length of Stay
- Number of Passengers
- Flight Duration
- Booking Origin
- In-Flight Meals
- Extra Baggage
- Preferred Seat

These features contributed the most to the predictive power of the model.

---

# 💼 Business Insights

The analysis produced several valuable insights:

- Customers booking further in advance exhibited different booking behaviors.
- Flight departure time influenced booking completion.
- Trip duration played an important role.
- Customers selecting additional services (meals, baggage, preferred seats) were more likely to complete bookings.
- Customer origin also contributed to differences in booking behavior.

These insights can help British Airways better understand customer purchasing patterns and support future marketing strategies.

---

# 🛠️ Technologies Used

## Programming Language

- Python

## Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Development Environment

- Jupyter Notebook

---

# 📚 Machine Learning Workflow

```
Business Problem
        │
        ▼
Data Collection
        │
        ▼
Data Understanding
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
One-Hot Encoding
        │
        ▼
Train-Test Split
        │
        ▼
Random Forest Model
        │
        ▼
Prediction
        │
        ▼
Model Evaluation
        │
        ▼
Cross Validation
        │
        ▼
Feature Importance
        │
        ▼
Business Insights
```

---

# 🎯 Skills Demonstrated

## Data Analysis

- Data Exploration
- Data Cleaning
- Exploratory Data Analysis
- Statistical Analysis
- Data Visualization

---

## Machine Learning

- Data Preprocessing
- Feature Engineering
- One-Hot Encoding
- Random Forest Classification
- Model Evaluation
- Cross Validation
- Feature Importance Analysis

---

## Business Skills

- Business Problem Understanding
- Predictive Analytics
- Decision Support
- Business Insight Generation
- Executive Reporting

---

# 📚 Key Learnings

This project demonstrated that building a machine learning model involves much more than training an algorithm.

A successful predictive model requires:

- Understanding the business objective.
- Preparing high-quality data.
- Selecting an appropriate algorithm.
- Evaluating model performance.
- Interpreting results in a business context.

The simulation reinforced the importance of combining technical skills with business understanding to solve real-world problems.

---

# 🏁 Conclusion

This project successfully developed a Random Forest classification model to predict customer booking behavior using historical booking data.

By following a complete machine learning pipeline—from data exploration and preprocessing to model evaluation and feature interpretation—the project demonstrated how predictive analytics can support business decision-making in the airline industry.

Beyond building the model, the project emphasized the importance of transforming analytical results into meaningful business insights that can help improve customer engagement and strategic planning.

---
