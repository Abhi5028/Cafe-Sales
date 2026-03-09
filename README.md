This `README.md` is designed to showcase your project to recruiters and fellow data analysts. It highlights your technical skills in **Power Query**, **DAX**, and **Data Visualization**.

---

# Cafe Sales Analysis Dashboard ☕📊

## Project Overview

This project involves transforming a "dirty" cafe sales dataset into a functional, interactive Power BI dashboard. The goal was to clean irregular data, handle missing values, and calculate key performance indicators (KPIs) like **Total Revenue** and **Month-over-Month (MoM) Growth** to provide actionable business insights.

## Key Features

* **Data Cleaning:** Resolved issues with "ERROR" and "UNKNOWN" placeholders, missing values, and incorrect data types using Power Query.
* **Advanced DAX:** Implemented time-intelligence measures to track sales trends and growth percentages.
* **Interactive Visuals:** Dynamic filtering by Date and Location to drill down into specific sales performance.
* **MoM Tracking:** A dedicated KPI card to visualize performance changes against the previous month.

## Data Cleaning Steps (Power Query)

The raw dataset (`dirty_cafe_sales.csv`) required significant preprocessing:

1. **Standardization:** Replaced text-based errors ("ERROR", "UNKNOWN") with `null` values.
2. **Type Conversion:** Forced columns like `Quantity` and `Price Per Unit` into numeric formats to enable calculation.
3. **Custom Logic:** Created a `Calculated Total` column ($Quantity \times Price\ Per\ Unit$) to bypass corrupted data in the original `Total Spent` field.
4. **Text Grooming:** Trimmed leading/trailing spaces and standardized item names using "Capitalize Each Word."

## Dashboard Insights

The dashboard answers critical business questions:

* **Revenue Leaders:** Which menu items (Coffee, Cake, Sandwiches, etc.) generate the most income?
* **Growth Trends:** How is the cafe scaling month-to-month?
* **Operational Efficiency:** Identifying the ratio of "In-store" vs. "Takeaway" orders.
* **Payment Preferences:** Understanding the popularity of Digital Wallets vs. Cash/Credit Card.

## Tech Stack

* **Tool:** Power BI Desktop
* **Data Source:** CSV
* **Language:** Power Query (M) and DAX (Data Analysis Expressions)

## How to Use

1. Download the `dirty_cafe_sales.csv` and the `.pbip` file.
2. Open the `.pbip` file in Power BI Desktop.
3. If prompted, update the data source path to point to the CSV on your local machine.
4. Interact with the slicers to filter data by month or location.

---

### Author

**Abhiroop Ghosh** *Data Analyst & Business Intelligence Enthusiast*

---

Would you like me to add a section for **Future Scope** (like adding predictive forecasting) or include a specific description for your **LinkedIn** profile?
