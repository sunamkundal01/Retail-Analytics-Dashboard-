# Online Retail Data Analytics

## Overview

This project analyzes online retail data using **Python**, **SQL**, and **Power BI**. It transforms raw sales data into an interactive dashboard that shows customer behavior, sales trends, and product returns.

### Tools Used

- **Python** - Clean and prepare the data
- **SQL** - Query and analyze the data
- **Power BI** - Create interactive dashboards

### Dataset

This project uses the [Online Retail dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail) from UCI Machine Learning Repository. The dataset contains sales data from 2009-2011 in an Excel file with two sheets.

![image](https://github.com/user-attachments/assets/6a8d4ee4-9a59-4f39-ba62-9b3113f91423)

### Project Workflow

1. **Python** - Combine and clean the two Excel sheets
2. **SQL** - Analyze the cleaned data
3. **Power BI** - Build the dashboard

**Note:** Raw data files are not included in this repository due to file size limits.

---

## Step 1: Data Cleaning with Python

This script reads the Excel file, combines both sheets, removes missing values and duplicates, and saves the clean data to a SQLite database.

```python
import pandas as pd
import sqlite3

# Read both sheets
df1 = pd.read_excel("online_retail_II.xlsx", sheet_name="Year 2009-2010")
df2 = pd.read_excel("online_retail_II.xlsx", sheet_name="Year 2010-2011")

# Combine both sheets
df_comb = pd.concat([df1, df2], ignore_index=True)

## CLEANING
# Drop NaNs and make a deep copy to avoid SettingWithCopyWarning
df_nonan = df_comb.dropna().copy()

# Drop duplicates
df_clean = df_nonan.drop_duplicates().copy()

# Convert InvoiceDate to datetime
df_clean["InvoiceDate"] = pd.to_datetime(df_clean["InvoiceDate"], errors="coerce")

# Create new columns extracting the year, month, and others from InvoiceDate
df_clean["Year"] = df_clean["InvoiceDate"].dt.year
df_clean["Month"] = df_clean["InvoiceDate"].dt.month
df_clean["DayOfWeek"] = df_clean["InvoiceDate"].dt.day_name()
df_clean['Week'] = df_clean['InvoiceDate'].dt.isocalendar().week
df_clean['Quarter'] = df_clean['InvoiceDate'].dt.quarter

# Convert Customer ID to int
df_clean["Customer ID"] = df_clean["Customer ID"].astype("int")

# Renaming columns for SQL friendliness
df_clean.columns = df_clean.columns.str.lower().str.replace(" ", "_")

## Save with SQLite
conn = sqlite3.connect("online_retail_clean.db")
df_clean.to_sql("retail_data", conn, index=False, if_exists="replace")
conn.close()
```

**What this does:**

- Reads both Excel sheets (2009-2010 and 2010-2011)
- Combines them into one dataset
- Removes missing values and duplicates
- Creates date columns (Year, Month, Week, Quarter, Day of Week)
- Renames columns to work with SQL
- Saves the clean data to SQLite database

---

## Step 2: SQL Analysis

This script runs SQL queries on the clean data and creates CSV files for Power BI.

```python
# SQL ANALYSIS + PREP FOR POWER BI

import sqlite3
import pandas as pd

conn = sqlite3.connect("online_retail_clean.db")

# sales_sumamry df
query1 = """
    SELECT customer_id,
           invoice,
           description,
           country,
           year,
           month,
           week,
           price,
           quantity AS total_quantity,
           quantity * price AS total_revenue,
           invoicedate
    FROM retail_data
    WHERE quantity > 0
"""
sales_summary = pd.read_sql_query(query1, conn)

# products_by_quantity df
query2 = """
    SELECT invoice,
           stockcode,
           description,
           quantity AS total_quantity
    FROM retail_data
    WHERE quantity > 0
    ORDER BY total_quantity DESC
"""
products_by_quantity = pd.read_sql_query(query2, conn)

# customer_activity df
query3 = """
    SELECT customer_id,
           invoice,
           quantity * price AS total_spent,
           MAX(invoicedate) AS last_purchase_date,
           COUNT(DISTINCT year || '-' || month) AS active_months
    FROM retail_data
    GROUP BY customer_id
    ORDER BY total_spent DESC
"""
customer_activity = pd.read_sql_query(query3, conn)

# returns_summary df
query4 = """
    SELECT customer_id,
           invoice,
           country,
           year,
           month,
           week,
           stockcode,
           description,
           price,
           quantity AS total_returns_quantity,
           quantity * price AS total_returns_value,
           invoicedate
    FROM retail_data
    WHERE quantity < 0
"""
returns_summary = pd.read_sql_query(query4, conn)

conn.close()

# Save to CSV
sales_summary.to_csv("sales_summary.csv", index=False)
products_by_quantity.to_csv("products_by_quantity.csv", index=False)
customer_activity.to_csv("customer_activity.csv", index=False)
returns_summary.to_csv("returns_summary.csv", index=False)
```

**What this creates:**

- `sales_summary.csv` - All sales transactions with revenue
- `products_by_quantity.csv` - Product sales (no returns)
- `customer_activity.csv` - Customer spending and activity
- `returns_summary.csv` - Product returns data

These CSV files are ready to import into Power BI.

---

## Dashboard (Power BI)

### Dashboard Theme Rationale

To provide flexibility and enhance user experience, I’ve designed **two versions of the dashboard** using Power BI: one in a **light theme**, and one in a **dark theme**.

I genuinely like both — and I believe each has its own strengths, depending on the **audience**, the **context**, or even the **time of day** they’re being used.

![thumbnail](https://github.com/user-attachments/assets/29d6cfba-f979-4120-87cf-a49556f1c655)

- **Light Version**  
  Ideal for executive presentations, printed reports, and daytime reviews.  
  It offers a clean, minimal aesthetic that works well for clarity and formal communication.

- **Dark Version**  
  Designed with modern usability in mind — great for internal teams, large display screens, or evening usage.  
  It enhances contrast and helps data patterns pop visually.

By presenting both, the goal is to give users the option to choose the experience that best fits their needs — whether it's clarity in the boardroom or focus during deep-dive analytics.

---

### DAX Formulas

**Key Metrics:**

```dax
Total Revenue = SUM(sales_summary[total_revenue])

Total Quantity Sold = SUM(sales_summary[total_quantity])

Total Invoices = DISTINCTCOUNT('sales_summary'[invoice])

Revenue per Costumer = [Total Revenue]/[Total Costumers]

Average Order Value = [Total Revenue] / [Total Invoices]

Total Returns Value = SUM(returns_summary[total_returns_value])

Total Returns Count = COUNT(returns_summary[total_returns_quantity])

Returns Percentage = DIVIDE([Total Returns Value], [Total Revenue])

Products Count = COUNT(products_by_quantity[total_quantity])

Revenue per Product = DIVIDE([Total Revenue], [Products Count])

Number of Costumers = DISTINCTCOUNT(customer_activity[customer_id])
```

### Customer Type Column

This custom column classifies customers based on how many months they were active:

- **Inactive** - Active 2 months or less
- **Normal** - Active 3-5 months
- **Active** - Active 6+ months

```dax
Customer Type =
IF(
    [active_months] <= 2,
    "Inactive",
    IF(
        [active_months] <= 5,
        "Normal",
        "Active"
    )
)
```

---

### Dashboard Components

**Main KPIs (Top Panel):**

- Total Revenue
- Total Quantity Sold
- Revenue per Costumer
- Returns Percentage
- Total Returns Count
- Total Returns Value

**Interactive Charts:**

- Total Quantity Sold over time
- Revenue per Customer over time
- Total Returns Value and Total Revenue by Week
- Total Returns Count over time
- Total Revenue by month and year

**Customer Analysis:**

- Customer table showing Country, Active Months, Customer Type, and Total Revenue

**Returns Analysis:**

- Total Returns Value over time
- Returns by Country (treemap)
- Revenue vs Returns by Product

**Customer Loyalty:**

- Customer count and revenue by active months

**Pricing Trends:**

- Average Order Value and Average Price by week

**Filters:**

- Customer Type
- Year
- Country

---

## Key Findings

### Project Summary

This project shows how to:

- Clean and prepare data with Python and SQL
- Build interactive dashboards with Power BI
- Turn raw data into business insights

### Customer Insights

**The 80/20 Rule:**

- Active customers (27% of total) generate 80% of revenue ($13.37M out of $17.37M)
- 1,597 active customers out of 5,942 total customers
- More active customers spend significantly more

**Recommendation:** Focus marketing and loyalty programs on active customers.

### Returns Analysis

- Return rate is under 20% (healthy customer satisfaction)
- Inactive customers have the highest return rates
- United Kingdom: $14M revenue, $906.7K returns (largest market)

### Product & Pricing

- Top product: "Regency Cakestand 3 Tier" with $277K revenue
- Product prices stayed stable throughout the year
- Average Order Value shows seasonal peaks (likely bulk purchases)
- UK shows price variations across different customer segments

---

## Installation

### Requirements

- Python 3.7+
- Power BI Desktop

### Setup Steps

**1. Get the Code**

```cmd
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

Or download and extract the ZIP file.

**2. Create Virtual Environment** (recommended)

```cmd
python -m venv venv
venv\Scripts\activate
```

**3. Install Packages**

```cmd
pip install pandas openpyxl sqlite3
```

**4. Download Dataset**

Get the [Online Retail dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail) and save `online_retail_II.xlsx` in the project folder.

**5. Clean the Data**

```cmd
python etl_cleaning_sql_load.py
```

**6. Generate CSV Files**

```cmd
python sql_analysis_export.py
```

**7. Open Power BI**

1. Open Power BI Desktop
2. Import the CSV files
3. Use DAX formulas from the `dax_formulas` folder
4. Explore the dashboard

### Common Issues

- **Import errors:** Check all packages are installed
- **Dataset not found:** Verify `online_retail_II.xlsx` is in the project folder
- **Python errors:** Ensure Python 3.7+ is installed
