# 🍕 Plato's Pizza Sales Analysis (Power BI)

## Project Overview

This project analyses Plato's Pizza sales performance in 2015 using
Power BI. The goal is to explore ordering patterns, product performance,
and seasonal trends to generate insights that support business decisions
such as staffing, inventory management, and promotional strategies.

The dashboard provides an interactive view of sales performance,
allowing users to explore data by time, pizza category, and product
performance.

------------------------------------------------------------------------

## Project Objectives

The project aims to answer the following business questions:

-   Which pizzas generate the highest revenue and sales?
-   How does demand fluctuate by hour, day, and month?
-   How do sales vary across pizza categories?
-   What are the busiest days and peak ordering hours?
-   How does performance compare across months?

These insights help improve operational efficiency and business
planning.

------------------------------------------------------------------------

## Dataset

Dataset: Pizza Place Sales Dataset (Maven Analytics)

Tables used in the analysis:

-   Orders
-   Order Details
-   Pizzas
-   Pizza Types

The dataset contains order transactions for a pizza restaurant across
the year 2015.

------------------------------------------------------------------------

## Data Preparation

Data preparation and transformation were performed in Power BI using
Power Query.

Key steps included:

-   Creating a **Date table for 2015**
-   Extracting **Order Hour** from the order time column
-   Creating additional date attributes:
    -   Month
    -   Month Name
    -   Day of Week
    -   Day Name
    -   Start of Week
    -   Start of Month
    -   Start of Quarter
-   Checking for errors and missing values
-   Correcting data types (text → date where necessary)
-   Creating relationships between tables

These steps allowed better time-based analysis and dashboard filtering.

------------------------------------------------------------------------

## Data Model

The data model follows a **star schema structure**.

Fact Tables: - Order Details - Date Table

Dimension Tables: - Orders - Pizzas - Pizza Types

Relationships were created to support accurate aggregations and
filtering.

------------------------------------------------------------------------

## Dashboard Features

### KPI Cards

-   Total Revenue
-   Total Orders
-   Total Quantity Sold
-   Best-selling Pizza
-   Highest Revenue Pizza
-   Busiest Day

### Visualisations

-   Line Chart: Weekly revenue trend
-   Pie Chart: Revenue by pizza category
-   Matrix Heatmap: Orders by date and hour
-   Table: Best-selling pizza in each category

### Interactive Features

-   Month slicer
-   Navigation buttons
-   Dynamic tooltips
-   Interactive filtering across visuals

------------------------------------------------------------------------

## Key Insights

### Sales Trends

Sales follow a pattern where demand is stronger in the middle of the
month and lower at the beginning and end.

### Monthly Performance

Best Month: **July** - Orders: \~1.94K - Revenue: \~\$72K

Weakest Month: **October** - Orders: \~1.65K - Revenue: \~\$64K

### Peak Ordering Hours

-   12 PM -- 1 PM (Lunch)
-   4 PM -- 5 PM (Early dinner)

### Quiet Hours

-   Before 11 AM
-   After 11 PM

### Product Mix

Revenue distribution among pizza categories is relatively balanced,
showing a stable product mix.

------------------------------------------------------------------------

## Business Recommendations

**Staffing Optimisation** Increase staffing during peak lunch and dinner
periods.

**Operating Hours** Focus operations between **11 AM -- 11 PM**, when
most demand occurs.

**Promotions** Introduce discounts during slow hours (morning and late
night) to increase demand.

**Monthly Campaigns** Promote special offers at the beginning and end of
the month when sales tend to drop.

**Inventory Planning** Prepare higher inventory levels for **July**, the
strongest demand month.

------------------------------------------------------------------------

## Tools Used

-   Power BI Desktop
-   Power Query
-   DAX
-   Data Modelling

------------------------------------------------------------------------

## Repository Structure

    Power-BI-Pizza-Sales
    │
    ├── Final Project.pbix
    ├── data_dictionary.csv
    ├── README.md
    └── images/
        └── dashboard_preview.png

------------------------------------------------------------------------

## Author

**Vy Dang**\
Power BI Sales Analysis Project\
2026
