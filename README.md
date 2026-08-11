# Call Center's Employee Dashboard

An interactive Excel dashboard analyzing call center performance across representatives, built with pivot tables, charts, and slicers for dynamic filtering.

## Overview

This project tracks and visualizes 1,000 customer service calls handled by call center representatives. It combines raw call logs, customer demographics, and pivot-based KPIs into a single-page dashboard for quick performance review.

## Dataset

- **calls** — 1,000 records with Call Number, Customer ID, Representative, Date of Call, Duration, Purchase Amount, Satisfaction Rating, Fiscal Year, Day of Week, Duration Bucket, and Rounded Rating.
- **customers** — Customer ID, Gender, Age, and City for demographic context.
- **Data / pivot** — Supporting tables and pivot calculations that feed the dashboard visuals.

## Dashboard (Sheet2)

Key metrics displayed:
- **Total Calls** — overall call volume
- **Total Amount** — total purchase value generated (₹ 96,623)
- **Total Duration** — cumulative call duration
- **Average Rating** — 3.9 average satisfaction score
- **Happy Callers** — count of customers with high satisfaction ratings

Visualizations include:
- Calls by representative
- Amount by representative
- Rating trends by representative

A **Representative slicer** allows filtering the entire dashboard by individual employee, making it easy to compare performance across the team.

## Tools Used

- Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, Power Query)

## How to Use

1. Download `Call_Center's_Emp_Dashboard.xlsx`
2. Open in Microsoft Excel
3. Use the Representative slicer on Sheet2 to filter results by employee
4. Explore the `calls`, `customers`, `Data`, and `pivot` sheets for underlying data

## Key Insights

- Enables quick comparison of call volume, revenue, and customer satisfaction per representative
- Highlights top and underperforming employees by rating and call duration
- Useful template for any call center performance tracking use case

## Author

Sambit Nayak
[GitHub](https://github.com/496529) 
[LinkedIn](https://www.linkedin.com/in/sambit-nayak-0b2a4a350/)
