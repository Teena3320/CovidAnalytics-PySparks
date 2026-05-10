# COVID-19 Data Analytics Pipeline (PySpark)

# Project Overview
This project builds an end-to-end data analytics pipeline using PySpark to analyze global COVID‑19 trends from multiple real-world datasets.
The pipeline includes:

Data ingestion from multiple CSV files
Data cleaning and preprocessing
Handling missing values and duplicates
Standardizing inconsistent country names
Aggregations and KPI generation
Time-series and trend analysis
Feature engineering
Exporting datasets for visualization

The objective is to transform raw COVID‑19 data into meaningful insights for analysis and reporting.

# Business Problem
During the COVID‑19 pandemic, organizations required fast and reliable insights such as:

Which countries were most affected?
Which WHO regions had the highest recovery rates?
When did global cases peak?
Which countries had high active case burdens?
How did population size impact infection rates?

This project simulates how a data analytics team processes large datasets to answer these questions.

# Tech Stack

PySpark → Data processing
Python → Scripting
Spark SQL → Querying
CSV / Parquet → Storage
Matplotlib / Plotly / Power BI → Visualization

# Datasets Used

full_grouped.csv → Daily country-level trends
covid_19_clean_complete.csv → Historical data
country_wise_latest.csv → Latest country stats
day_wise.csv → Global daily trends
usa_county_wise.csv → US county-level data
worldometer_data.csv → Population data


# Pipeline Workflow
Data Loading → Data Cleaning → Standardization → Transformation
→ Analytics → Feature Engineering → Output Storage → Visualization


# Data Cleaning

Filled missing values in Province/State with "Unknown"
Removed duplicate records
Converted data types
Handled null values


# Data Standardization
Country names were standardized across datasets:

US → USA
Taiwan* → Taiwan
Burma → Myanmar


# Feature Engineering
New columns created:

Recovery Rate = (Recovered / Confirmed) × 100
Death Rate = (Deaths / Confirmed) × 100
Infection Rate = (TotalCases / Population) × 100

Severity categories:

Low → < 10K
Medium → 10K–100K
High → 100K–1M
Critical → > 1M


# Analytics Performed

# Aggregations

Top 10 countries by confirmed cases
Top 10 countries by death rate
WHO region-wise total cases


# Time-Series Analysis

Daily global new cases trend
Daily death growth percentage
Monthly case growth


# Window Functions

Top 5 countries per WHO region
Country-wise daily case increase


# Join Analysis

Compared multiple datasets
Identified data mismatches


# Geographic Analysis

USA state-wise distribution
Latitude-longitude case clustering


# Output Files
Generated datasets:

top_countries.csv
region_summary.csv
daily_trend.csv
mortality_report.csv
recovery_report.csv

Also exported in Parquet format (optional).

# Visualizations
Created using:

Matplotlib

Charts include:

Bar chart → Top countries
Line chart → Daily trends
Pie chart → Region distribution

# Key Insights

## Highest Death Rate
Countries with lower healthcare efficiency showed higher fatality ratios.

## Fastest Recovering Region
Regions like Europe and Western Pacific showed higher recovery performance.

## Global Peak
COVID‑19 cases globally peaked around June–July 2020.

## Best Recovery Countries
Countries with recovery rates above 90% handled the outbreak effectively.

## High-Risk Countries
Countries where:
Active cases > Recovered cases

indicate ongoing outbreak pressure.

# Conclusion
This project demonstrates how PySpark can be used to build a scalable data analytics pipeline, enabling efficient processing of large datasets and generating meaningful insights for decision-making.

# Future Improvements

Real-time streaming analytics
Cloud integration (Azure / AWS)
Advanced dashboards
Machine learning predictions


# Author
Sebastian / Teena
Data Analytics Intern