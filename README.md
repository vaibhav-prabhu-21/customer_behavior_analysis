Customer Shopping Behavior Analysis

End-to-End Data Analytics Project using Python, PostgreSQL & Power BI

📌 Overview

This project performs an end-to-end analysis of customer shopping behavior using Python for data exploration and cleaning, PostgreSQL for structured querying, and Power BI for interactive dashboard visualization.

The goal of this project is to extract meaningful insights from customer transaction data and present them in a structured and business-friendly format to support decision-making.

This project demonstrates real-world skills in:

Data cleaning
Exploratory Data Analysis (EDA)
SQL querying
Dashboard development
Insight generation
📂 Dataset Information


Dataset: Customer Shopping Behavior Dataset

The dataset includes customer purchase information such as:

Customer ID
Age
Gender
Product Category
Purchase Amount
Location
Payment Method
Shopping Frequency


🛠 Tools & Technologies Used

Tool	            Purpose
Python	          Data loading, cleaning, EDA
Pandas	          Data manipulation
Matplotlib	      Data visualization
Seaborn	          Statistical plots
PostgreSQL	      SQL-based data analysis
Power BI	        Interactive dashboard creation



🔄 Project Workflow

Step 1: Data Loading (Python)

Dataset imported using Pandas and checked for:

shape of dataset
column names
data types
sample records


Step 2: Exploratory Data Analysis (EDA)

Python script automatically performs:

summary statistics generation
missing value detection
duplicate record detection
categorical value distribution analysis
numerical feature distribution plots
correlation heatmap generation


Step 3: Data Cleaning

Performed cleaning operations such as:

removing duplicate rows
handling missing values
correcting data types
renaming columns for readability

Prepared dataset for SQL querying and dashboard usage.


Step 4: SQL Analysis using PostgreSQL

Cleaned dataset imported into PostgreSQL server and analyzed using SQL queries such as:

total purchase analysis
category-wise revenue calculation
gender-wise spending comparison
location-based purchase trends
payment method usage analysis

SQL helped generate structured business insights from cleaned data.


Step 5: Power BI Dashboard Development

Interactive Power BI dashboard created to visualize:

total revenue summary
customer demographics distribution
product category performance
payment method usage
location-based purchase behavior
shopping frequency insights


📊 Dashboard Features

The dashboard includes:

KPI Cards for quick metrics overview
Bar charts for category comparison
Pie charts for demographic distribution
Trend visualization
Interactive filters for dynamic analysis



Project helped identify:

customer spending patterns
top-performing product categories
most frequently used payment methods
demographic influence on purchases
regional shopping behavior trends



▶️ How to Run This Project
Step 1: Clone Repository
git clone https://github.com/your-username/customer-shopping-analysis.git
Step 2: Install Required Libraries
pip install pandas numpy matplotlib seaborn psycopg2
Step 3: Run Python Script
python analysis.py

This script automatically:

loads dataset
performs EDA
cleans dataset
prepares data for SQL analysis
Step 4: Run PostgreSQL Queries

Open PostgreSQL and execute:

queries.sql

to generate analytical outputs.

Step 5: Open Power BI Dashboard

Open:
dashboard.pbix



📁 Project Structure
Customer-Shopping-Behavior-Analysis/

│
├── dataset/
│
├── python/
│   └── analysis.py
│
├── sql/
│   └── queries.sql
│
├── powerbi/
│   └── dashboard.pbix
│
└── README.md

 Conclusion

This project demonstrates a complete data analytics pipeline starting from raw dataset exploration to business insight visualization using industry-standard tools.
