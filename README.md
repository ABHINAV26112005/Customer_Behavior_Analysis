# Customer Shopping Behavior Analysis

## Overview
Author - Abhinav Tank

This project focuses on analyzing customer shopping behavior using Python, SQL, PostgreSQL, and Power BI. The goal was to transform raw transactional data into actionable business insights by performing data cleaning, exploratory data analysis (EDA), SQL-based business analysis, and dashboard visualization.

The project demonstrates an end-to-end data analytics workflow commonly used in real-world business environments.

---

## Dataset

The dataset contains customer purchase transactions across multiple product categories.

### Dataset Information

* Total Records: 3,900
* Total Columns: 18

### Key Features

* Customer demographics (Age, Gender, Location)
* Product information (Category, Item Purchased, Color, Size)
* Purchase details (Purchase Amount, Season)
* Customer behavior metrics
* Subscription and discount information
* Shipping type and review ratings

---

## Tools & Technologies Used

| Tool             | Purpose                 |
| ---------------- | ----------------------- |
| Python           | Data Cleaning & EDA     |
| Pandas           | Data Manipulation       |
| PostgreSQL       | Database Storage        |
| SQL              | Business Query Analysis |
| Power BI         | Dashboard Visualization |
| Jupyter Notebook | Development Environment |
| Gamma            | Presentation Creation   |

---

## Project Workflow

### 1. Data Loading & Exploration

* Loaded dataset using Pandas
* Performed initial exploration using:

  * `df.info()`
  * `df.describe()`
  * Null value checks

### 2. Data Cleaning

* Handled missing values
* Standardized column names using snake_case
* Removed redundant columns
* Improved dataset consistency

### 3. Feature Engineering

Created additional analytical columns such as:

* `age_group`
* Purchase frequency metrics

### 4. Database Integration

* Connected Python with PostgreSQL using SQLAlchemy
* Loaded cleaned dataset into PostgreSQL database

### 5. SQL Business Analysis

Performed multiple business-focused SQL analyses including:

* Revenue by gender
* High-spending discount users
* Top-rated products
* Shipping type comparison
* Subscription behavior analysis
* Customer segmentation
* Category-wise top-selling products
* Revenue contribution by age groups

### 6. Power BI Dashboard

Built an interactive dashboard to visualize:

* Revenue metrics
* Sales by category
* Subscriber percentage
* Revenue by gender
* Revenue by age group
* Product performance insights

---

## Key Insights

* Male customers generated higher revenue compared to female customers.
* Certain products showed high dependency on discounts.
* Loyal customers represented the largest customer segment.
* Express shipping users had slightly higher average spending.
* Subscription users contributed significantly to overall revenue.

---

## Dashboard Preview

The Power BI dashboard includes:

* KPI Cards
* Bar Charts
* Donut Charts
* Interactive Filters
* Revenue & Sales Analysis

---

## Business Recommendations

* Improve customer loyalty programs
* Promote subscription benefits
* Optimize discount strategies
* Focus marketing efforts on high-revenue customer groups

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-link>
```

### 2. Install Required Libraries

```bash
pip install pandas sqlalchemy psycopg2-binary
```

### 3. Run Jupyter Notebook

Open:

```bash
customer_shopping_behaviour_analysis.ipynb
```

### 4. Setup PostgreSQL

* Create a PostgreSQL database
* Update database credentials in the notebook
* Run SQL scripts

### 5. Open Power BI Dashboard

Open the `.pbix` dashboard file in Power BI Desktop.

---

## Project Outcome

This project showcases practical skills in:

* Data Cleaning
* Exploratory Data Analysis
* SQL Querying
* Database Management
* Dashboard Development
* Business Problem Solving

It is designed as a portfolio-ready project for Data Analyst roles.

---
