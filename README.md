# PLP Data Analysis Assignment 4: Student Performance EDA and Duka Board Report

## Project Overview

This project contains two data analysis engagements completed using Python, Pandas, NumPy, Matplotlib and Plotly.

**Engagement 1: County Education Office – Student Performance Analysis**

Analysis of student attendance, study hours, school types and academic performance.

**Engagement 2: Duka Electronics – Sales Analysis and Board Report**

Analysis of sales performance across branches, products, months and sales channels, with findings and recommendations presented for business decision-making.

The datasets are synthetic and were created for learning and analysis purposes. The findings should not be interpreted as actual education or business statistics.

---

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Plotly
- Excel / Google Sheets

---

# Engagement 1: County Education Office

## Objective

The objective was to explore student performance and investigate relationships between attendance, study hours and academic results.

The analysis compared performance across counties, genders, school types, attendance bands and study-hour quartiles.

## Dataset

The student dataset contains 1,200 generated records and includes:

- Student ID
- County
- School type
- Gender
- Attendance rate
- Study hours
- Mathematics score
- English score
- Science score

The dataset was generated using NumPy's random number generator with seed 55.

## Key Findings

1. English had the strongest correlation with average student performance (0.827).
2. Science and Mathematics also had strong positive correlations (0.815 and 0.814).
3. Study hours had a positive correlation of 0.704 with average performance.
4. Private schools recorded a higher average score (76.01) than public schools (70.46).
5. Kisumu recorded the highest average score (73.07), while Turkana recorded the lowest (70.97).

## Recommendations

- Encourage consistent attendance and effective study habits.
- Provide targeted academic support to students who are at risk.
- Investigate differences in performance across counties and school types.

## Limitations

- The dataset is synthetic.
- Correlation does not establish causation.
- Other factors not included in the dataset may influence student performance.
- The findings cannot be generalised to all schools or students.

---

# Engagement 2: Duka Electronics

## Objective

The Duka Electronics engagement analysed sales performance during the first half of 2026, from January to June.

The analysis aimed to identify revenue trends, compare branch performance, evaluate product contributions and understand sales channel performance.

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

## Executive Summary

Duka Electronics generated total revenue of **KES 71,792,500** from 1,000 orders and 3,012 units sold during H1 2026.

Nairobi was the highest-performing branch, generating KES 26,106,100, while Eldoret recorded the lowest revenue at KES 8,844,200.

Laptops generated the highest product revenue at KES 41,535,000, followed by tablets at KES 19,348,000.

April recorded the highest monthly revenue of KES 13,518,300. Revenue declined in May and June.

## Key Findings

- Nairobi contributed the highest branch revenue.
- Laptops and tablets generated most of the product revenue.
- April was the strongest month.
- Revenue declined after April.
- In-store sales generated the highest revenue among the three sales channels.

## Recommendations

- Maintain sufficient stock of high-revenue products, especially laptops and tablets.
- Investigate the revenue decline after April.
- Review the performance of lower-revenue branches.
- Explore ways to improve online and phone-order sales.
- Monitor branch and product performance regularly.

---

## Board Report and Dashboard

The Duka board report presents the main business findings, visualisations and recommendations in a format intended to support management decisions.

The dashboard analysis focuses on:

- Monthly revenue trends
- Revenue by branch
- Revenue by product
- Revenue by sales channel
- Key performance indicators

The dashboard documentation is provided in `dashboard.md`.

**Looker Studio dashboard:** Add the published dashboard link here once available.

---

## Project Files

- `generate_data.py` – Generates the student performance dataset and checks for the Duka CSV file.
- `student_eda.ipynb` – Student performance exploratory data analysis.
- `Duka_Electronics_Analysis.ipynb` – Duka Electronics sales analysis.
- `board_report.ipynb` – Board report development.
- `dashboard.md` – Dashboard documentation.
- `dashboard_md.ipynb` – Dashboard-related notebook.
- `requirements.txt` – Python dependencies.
- `figures/` – Analysis charts and visualisations.
- `reports/` – Board report image.

## How to Run the Project

1. Install the required Python packages:

   `pip install -r requirements.txt`

2. Make sure `duka_sales.csv` is available in the same folder as `generate_data.py`.

3. Run the data generation script:

   `python generate_data.py`

4. Open the notebooks in Google Colab or Jupyter Notebook.

5. Run the notebook cells in order to reproduce the analysis and visualisations.

## Conclusion

The project demonstrates the use of data analysis to identify patterns, interpret results and communicate findings.

The student performance analysis highlights relationships between attendance, study habits and academic results. The Duka Electronics analysis identifies important sales trends and provides recommendations to support business decision-making.
