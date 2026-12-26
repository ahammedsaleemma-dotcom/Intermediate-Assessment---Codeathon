Power BI – Intermediate Assessment (Codeathon)

Project Overview

This project was completed as part of the Power BI Intermediate Assessment. The objective was to clean and transform a sales dataset, create meaningful visualizations, and apply DAX calculations to gain insights into sales and profit performance.

Dataset

File: SalesData_1000Rows_WithIssues_copy.csv

The dataset contains 1,000+ sales records with the following columns:

OrderID

OrderDate

CustomerName

Region

Product

Category

Quantity

UnitPrice

Sales

Cost

Profit

Tasks Performed

Q1: Data Cleaning and Loading

Imported the CSV dataset into Power BI.

Handled missing values in CustomerName, Region, and Product columns.

Replaced missing values with "Unknown".

Removed duplicate rows.

Standardized the OrderDate column to a consistent Date format.

Loaded the cleaned dataset into the Power BI data model.

Q2: Visualizations and Insights

Created the following visualizations:

Pie Chart: Displayed order distribution across different regions.

Clustered Column Chart: Identified the Top 5 trending products based on order count.

Line Chart: Visualized the profit trend over time.

Q3: DAX Calculations

1. Calculated Table – EastRegionOrders

EastRegionOrders =
FILTER(
    'SalesData_1000Rows_WithIssues_copy',
    'SalesData_1000Rows_WithIssues_copy'[Region] = "East"
)

2. Calculated Column – ProfitCostDifference

ProfitCostDifference =
[Profit] - [Cost]

3. Calculated Measure – TotalProfit

TotalProfit =
SUM('SalesData_1000Rows_WithIssues_copy'[Profit])

Tools and Technologies

Microsoft Power BI Desktop

Power Query Editor

DAX (Data Analysis Expressions)

CSV Dataset

Key Learning Outcomes

Data cleaning and transformation using Power Query.

Handling missing values and duplicate records.

Working with date formats.

Creating interactive data visualizations.

Applying DAX calculated tables, calculated columns, and measures.

Analyzing regional order distribution and profit trends.

Project Status

Completed
