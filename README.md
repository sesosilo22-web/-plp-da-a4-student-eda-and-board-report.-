# PLP Data Analysis Assignment 3: Data Cleaning and Business Analysis

## Project Overview

This project contains two data analysis engagements completed using Python and data analysis techniques.

- **Engagement 1: County Education Office** – Analysis of student attendance, study hours and academic performance.
- **Engagement 2: Duka Electronics** – Analysis of sales performance across branches, products, months and sales channels.
- **Agent Data Cleaning** – Cleaning and standardisation of agent and agent transaction data.

The project demonstrates data inspection, cleaning, analysis, aggregation, visualisation and communicating findings.

The datasets are generated for learning and analysis purposes. The findings should not be interpreted as actual business or education statistics.

---

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Plotly
- Excel / Google Sheets

---

# Engagement 1: County Education Office

## Objective

The County Education Office engagement examined the relationship between student attendance, study hours and academic performance.

The analysis focused on identifying patterns in student performance and comparing results across counties, school types and attendance levels.

## Dataset

The generated dataset contains 1,200 student records with information including:

- Student ID
- County
- School type
- Gender
- Attendance rate
- Study hours
- Mathematics score
- English score
- Science score

## Key Findings

1. English had the strongest correlation with average student performance (0.827).
2. Science and Mathematics also had strong positive correlations with average performance (0.815 and 0.814).
3. Study hours had a positive correlation of 0.704 with average performance.
4. Private schools recorded a higher average score (76.01) than public schools (70.46).
5. Kisumu recorded the highest average score (73.07), while Turkana recorded the lowest (70.97).

## Recommendations

- Encourage effective study habits and consistent student attendance.
- Investigate factors contributing to differences in academic performance between counties and school types.

## Visualisations

The analysis included visualisations of:

- Study hours versus average score
- Average score distribution
- Average score by county

---

# Engagement 2: Duka Electronics

## Objective

The Duka Electronics engagement analysed sales performance during the first half of 2026 (January to June).

The objective was to identify sales trends, compare branch performance, evaluate product revenue and understand the contribution of different sales channels.

## Dataset

The Duka Electronics dataset contains 1,000 sales records and eight columns:

- Order ID
- Order date
- Branch
- Product
- Quantity
- Channel
- Unit price
- Revenue

## Data Quality Checks

The dataset was inspected for:

- Missing values
- Duplicate records
- Duplicate order IDs
- Data types
- Date validity

No missing values or duplicate records were identified in the inspected dataset.

## Executive Summary

Duka Electronics generated total revenue of **KES 71,792,500** from 1,000 orders and 3,012 units sold during H1 2026.

Nairobi was the highest-performing branch, generating KES 26,106,100, while Eldoret recorded the lowest branch revenue at KES 8,844,200.

Laptops generated the highest product revenue at KES 41,535
