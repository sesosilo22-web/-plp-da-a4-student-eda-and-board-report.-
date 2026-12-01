# PLP Data Analysis – Assignment 4
## Student Performance EDA and Duka Electronics Board Report

## Project Overview

This project presents two data analysis engagements completed using Python, Pandas and data visualisation tools.

**Engagement 1: Student Performance Analysis**

Explores student attendance, study hours and academic performance across counties and school types.

**Engagement 2: Duka Electronics Board Report**

Analyses sales performance during the first half of 2026, focusing on revenue trends, branch performance, product categories and sales channels.

The project demonstrates data inspection, exploratory data analysis, statistical analysis, visualisation and communicating findings to support decision-making.

The datasets are synthetic and are intended for educational purposes. Findings should not be interpreted as actual education or business statistics.

---

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Plotly
- GitHub
- Google Looker Studio

---

# Engagement 1: Student Performance Analysis

## Objective

The objective was to explore student academic performance and investigate how attendance, study hours, school type and subject scores relate to overall performance.

## Dataset

The synthetic dataset contains 1,200 student records, including:

- Student ID
- County
- School type
- Gender
- Attendance rate
- Study hours
- Mathematics score
- English score
- Science score

## Analysis Performed

- Numerical summary statistics and categorical distributions.
- Missing data and outlier inspection.
- Calculation of average student scores.
- Classification into At Risk, Meeting and Exceeding performance bands.
- Correlation analysis between academic variables.
- Comparison of performance across counties, genders and school types.
- Pivot tables comparing school-type performance across attendance bands and study-hour quartiles.
- Linear trendline analysis using NumPy.

## Key Findings

- English had the strongest correlation with average score (0.827).
- Science and Mathematics also had strong positive correlations (0.815 and 0.814).
- Study hours had a positive correlation of 0.704 with average score.
- Private schools recorded a higher average score (76.01) than public schools (70.46).
- Kisumu recorded the highest average score (73.07), while Turkana recorded the lowest (70.97).
- The school-type performance gap remained visible across attendance bands and study-hour quartiles.

## Recommendations

- Provide targeted academic support to students classified as At Risk.
- Encourage consistent attendance and effective study habits.
- Investigate differences in academic performance across counties and school types.

---

# Engagement 2: Duka Electronics Board Report

## Objective

The objective was to analyse Duka Electronics sales performance between January and June 2026 and present the findings in a format suitable for board-level decision-making.

## Dataset

The synthetic sales dataset contains 1,000 records and eight columns:

- Order ID
- Order date
- Branch
- Product
- Quantity
- Channel
- Unit price
- Revenue

## Data Quality Checks

The analysis included inspection of:

- Missing values
- Duplicate records
- Duplicate order IDs
- Data types
- Date validity

No missing values or duplicate records were identified in the inspected dataset.

## Executive Summary

Duka Electronics generated total revenue of **KES 71,792,500** from 1,000 orders and 3,012 units sold during H1 2026.

- Nairobi was the highest-performing branch, generating KES 26,106,100.
- Eldoret recorded the lowest branch revenue at KES 8,844,200.
- Laptops generated the highest product revenue at KES 41,535,000.
- April recorded the highest monthly revenue at KES 13,518,300.
- Revenue declined in May and June after the April peak.

## Visualisations

The sales analysis includes:

- Monthly revenue performance.
- Revenue by branch.
- Revenue by product.
- Revenue by sales channel.
- An interactive sales dashboard.
- A final board report visual.

## Recommendations

- Maintain sufficient stock of high-revenue products.
- Investigate the decline in revenue after April.
- Review the performance of lower-revenue branches.
- Identify opportunities
