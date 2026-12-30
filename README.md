# Super Store Sales Analysis Dashboard

## Project Overview

This project focuses on analysing Super Store sales data using Microsoft Power BI.

An interactive dashboard was developed to monitor key business metrics and evaluate sales performance, profitability, product categories, customer purchasing behaviour, shipping preferences, and regional contributions.

The dashboard provides users with the flexibility to explore business performance through interactive regional filters, allowing them to analyse sales trends across different geographical regions of India and compare business performance between 2019 and 2020.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning & Transformation
- Data Modelling
- Data Visualization
- Interactive Dashboard Design

## Dataset Description

The project is based on a CSV dataset containing transaction-level sales and order-related information.

**Super Store Sales Records.csv**

The dataset includes the following information:

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Segment
- Country
- City
- State
- Region
- Product ID
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Profit
- Returns
- Payment Mode
- Average Delivery Day

The dataset consists of **10,000 sales records**, covering the period from January 2019 to December 2020.

It includes sales information from 28 Indian states, providing an opportunity to analyse geographical and regional business performance.

## Data Preparation & Transformation

The dataset was imported into Microsoft Power BI, where Power Query was used to prepare and transform the data for analysis.

The following operations were performed:

- Checked and prepared the dataset for analysis.
- Verified date columns and their data types.
- Ensured consistency in geographical information, including Indian states and regions.
- Reviewed numerical fields such as Sales, Quantity, and Profit.
- Prepared the dataset for creating calculated measures and visualizations.

## Dashboard Features

The dashboard provides an overview of business performance through the following KPIs and visualizations:

**Key Performance Indicators (KPIs)**
- Total Orders
- Total Quantity Sold
- Total Sales
- Overall Profit
- Average Delivery Days

**Sales & Payment Analysis**
- Payment Mode Distribution (COD, Online, and Cards)
- Monthly Sales Trends for 2019 and 2020
- Sales by Shipping Mode

**Regional Analysis**
- Sales Percentage by Region
- State-wise Sales and Profit Distribution
- Interactive Regional Filtering (Central, East, North, South, and West)

**Product Analysis**
- Category-wise Sales Comparison
- Sub-Category-wise Sales Analysis

**Profitability Analysis**
- Monthly Profit Trends for 2019 and 2020
- Year-wise Profit Comparison

**Customer Analysis**
- Sales Contribution by Customer Segment (Consumer, Corporate, and Home Office)

## Key Objectives

- Evaluate the overall financial performance of the Super Store business.
- Analyse total sales, quantity, and profitability.
- Identify the contribution of different payment methods.
- Examine monthly sales and profit trends across two years.
- Compare sales performance across different shipping modes.
- Identify the best-performing product categories and sub-categories.
- Analyse regional sales contributions across India.
- Understand customer segment distribution.
- Compare business performance across different geographical regions.
- Convert transactional data into meaningful and understandable visual insights.

## Project Files

The repository is structured as follows:

```
Background Image/
│   └── Dark Background.jpg
│
├── Dataset/
│   └── Super Store Sales Records.csv
│
├── Screenshots/
│   ├── screenshot1.PNG
│   ├── screenshot2.PNG
│   ├── screenshot3.PNG
│   ├── screenshot4.PNG
│   ├── screenshot5.PNG
│   └── screenshot6.PNG
│
README.md
│
Super Store Sales Dashboard.pbix
```

## Dashboard Preview

The dashboard includes an interactive regional slicer that allows users to explore overall sales performance as well as individual regional performance.

### Overall Sales Dashboard

![Overall Dashboard](Screenshots/screenshot1.PNG)

### Regional Sales Analysis

The following views demonstrate how the dashboard changes dynamically when different regions are selected.

**Central Region**

![Central Region](Screenshots/screenshot2.PNG)

**East Region**

![East Region](Screenshots/screenshot3.PNG)

**North Region**

![North Region](Screenshots/screenshot4.PNG)

**South Region**

![South Region](Screenshots/screenshot5.PNG)

**West Region**

![West Region](Screenshots/screenshot6.PNG)

## Learning Outcomes

While developing this dashboard, I gained hands-on experience in:

- Importing and preparing sales datasets using Power BI.
- Performing data cleaning and transformation using Power Query.
- Developing DAX measures for calculating important business metrics.
- Creating interactive KPI cards and visualizations.
- Building monthly sales and profitability trend analyses.
- Using slicers to dynamically filter dashboard data.
- Analysing geographical and regional business performance.
- Comparing product categories, shipping modes, and customer segments.
- Designing professional dashboards with an effective visual layout.

## Conclusion

Developing this dashboard provided an opportunity to apply Power BI concepts to a retail business scenario.

It demonstrates how data preparation, DAX calculations, and interactive visualizations can be combined to analyse business performance, identify sales trends, and understand regional contributions.

Through this project, I further developed my skills in Data Analytics and Business Intelligence and gained practical experience in transforming raw sales data into meaningful business insights.
