# 📊 E-Commerce Sales Performance Dashboard (Power BI)

An interactive **Power BI dashboard** built to analyze e-commerce sales
performance, product category trends, and regional demand patterns.\
The project demonstrates the full analytics workflow - **data
cleaning, data modeling, DAX calculations, and dashboard UX design** -
to transform raw transactional data into actionable business insights.

------------------------------------------------------------------------

# 📌 Project Overview

E-commerce platforms generate large volumes of transactional data.
Without proper analytics, it becomes difficult for decision makers to
understand:

-   revenue performance trends
-   product category contribution
-   geographic demand distribution
-   growth patterns across time

This project builds a **complete business intelligence solution** that
enables stakeholders to explore sales performance through a structured
and interactive dashboard.

------------------------------------------------------------------------

# 🧠 Business Problem

E-commerce businesses must constantly monitor performance to optimize
product strategy and regional operations. However, raw transactional
data alone cannot easily answer questions such as:

-   How is total revenue trending over time?
-   Which product categories contribute the most to sales?
-   Which categories are growing the fastest?
-   Which regions and cities generate the most orders?
-   Are there seasonal patterns in sales performance?

Without analytics tools, decision makers struggle to:

-   identify high-growth product segments
-   optimize inventory and logistics
-   allocate marketing resources effectively
-   track business growth year over year

------------------------------------------------------------------------

# 🎯 Project Objective

The objective of this project is to build an **interactive analytics
dashboard** that:

-   converts raw data into a **clean analytical data model**
-   presents **executive-level KPIs**
-   provides insights into **product category performance**
-   analyzes **regional sales distribution**
-   implements **robust time-intelligence calculations**
-   applies **modern dashboard UX design**

------------------------------------------------------------------------

# 🏗 Dashboard Structure

The dashboard is divided into **three analytical layers**:

  Page                   | Purpose
  ---------------------- -----------------------------------
  1. Executive Overview    | High-level performance and trends
  2. Category Performance  | Product category insights
  3. Regional Performance  | Geographic sales analysis

------------------------------------------------------------------------

# 🖥 Executive Overview

The **Executive Overview page** provides a high-level summary of the
business performance.

## Key Metrics

-   Total Sales Revenue
-   Total Orders
-   Average Order Value
-   Quarterly Sales Distribution

## Key Visualizations

-   Sales trend over time
-   Top product categories by revenue
-   Top states by revenue
-   Top cities by revenue

------------------------------------------------------------------------

### Dashboard Preview

![Executive Dashboard](/images/Main.png)

------------------------------------------------------------------------

## Business Questions Answered

-   How much revenue has the business generated?
-   How are sales trending over time?
-   Which product categories generate the most revenue?
-   Which regions contribute most to sales?

------------------------------------------------------------------------

# 📦 Category Performance

The **Category Performance page** focuses on analyzing product category
behavior.

## Key Metrics

-   Top performing category
-   Top category revenue
-   Fastest growing category
-   Category contribution percentage

## Key Visualizations

-   Top categories by revenue
-   Category contribution distribution
-   Category order count
-   Category growth (latest year vs previous year)

------------------------------------------------------------------------

### Dashboard Preview

![Category Dashboard](/images/Category.png)

------------------------------------------------------------------------

## Business Questions Answered

-   Which product category generates the highest revenue?
-   Which categories contribute the largest share of total sales?
-   Which categories are experiencing the fastest growth?
-   Which categories drive the most orders?

------------------------------------------------------------------------

# 🌎 Regional Performance

The **Regional Performance page** analyzes geographic sales patterns.

## Key Metrics

-   Top state by revenue
-   Top city by revenue
-   State contribution percentage
-   Top state by order volume

## Key Visualizations

-   Top states by revenue
-   Geographic sales distribution map
-   Top states by order volume
-   Top cities by order volume

------------------------------------------------------------------------

### Dashboard Preview

![Regional Dashboard](/images/Regional.png)

------------------------------------------------------------------------

## Business Questions Answered

-   Which states generate the highest revenue?
-   Which cities produce the most orders?
-   How geographically concentrated are sales?
-   Which regions represent growth opportunities?

------------------------------------------------------------------------

# 🧩 Data Model

The dashboard uses a **star schema data model** for efficient analytics.

## Model Structure

### Fact Table

Fact_Sales

Contains transactional data including:

-   order_id
-   order_date
-   product_id
-   customer_id
-   price
-   freight_value

### Dimension Tables

Dim_Date\
Dim_Product\
Dim_Customer\
Dim_Seller

------------------------------------------------------------------------

## Data Model Diagram

![Data Model](/images/Data%20Model.png)

------------------------------------------------------------------------

## Why Star Schema?

The star schema was chosen because it:

-   improves query performance
-   simplifies DAX calculations
-   ensures clear filter propagation
-   creates scalable analytical models

------------------------------------------------------------------------

# 🧹 Data Cleaning & Transformation

Data preparation was performed using **Power Query**.

## Handling Duplicate Keys

Customer data contained duplicate IDs.

Duplicates were removed to create a clean dimension table.

Example transformation:

Remove duplicates → customer_id

------------------------------------------------------------------------

## Cleaning Category Names

Category names contained underscores and inconsistent formatting.

Example:

informatica_acessorios

Converted to:

Informatica Acessorios

Steps applied:

-   replace underscore with space
-   convert text to title case

![Power Query](/images/PQ.png)

------------------------------------------------------------------------

## Creating Date Dimension

A dynamic **date dimension table** was created using Power Query.

``` m
(StartDate as date, EndDate as date) =>
let
    StartDate = #date(Date.Year(StartDate), Date.Month(StartDate), Date.Day(StartDate)),
    EndDate = #date(Date.Year(EndDate), Date.Month(EndDate), Date.Day(EndDate)),
    GetDateCount = Duration.Days(EndDate - StartDate),
    GetDateList = List.Dates(StartDate, GetDateCount, #duration(1,0,0,0)),
    DateListToTable = Table.FromList(GetDateList, Splitter.SplitByNothing(), {"Date"})
in
    DateListToTable
```

Additional date attributes created:

-   Year
-   Quarter
-   Month
-   Week Number
-   Day of Week

------------------------------------------------------------------------

# 🔗 Data Relationships

Relationships were designed following a **dimension → fact model**.

Example:

Dim_Product\[product_id\] → Fact_Sales\[product_id\]\
Dim_Customer\[customer_id\] → Fact_Sales\[customer_id\]\
Dim_Date\[Date\] → Fact_Sales\[order_date\]

This structure ensures:

-   accurate filtering
-   simplified calculations
-   scalable model design

------------------------------------------------------------------------

# 🧮 Key DAX Measures

## Total Sales

``` dax
Total Sales =
SUMX(
    Fact_Sales,
    Fact_Sales[price] + Fact_Sales[freight_value]
)
```

------------------------------------------------------------------------

## Total Orders

``` dax
Total Orders =
DISTINCTCOUNT(Fact_Sales[order_id])
```

------------------------------------------------------------------------

## Average Order Value

``` dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders])
```

------------------------------------------------------------------------

## Total Sales Last Year

``` dax
Total Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Dim_Date[Date])
)
```

------------------------------------------------------------------------

## Year-to-Date Sales

``` dax
Total Sales YTD =
TOTALYTD([Total Sales], Dim_Date[Date])
```

------------------------------------------------------------------------

## Year-over-Year Growth

``` dax
YOY Sales % =
DIVIDE(
    [Total Sales] - [Total Sales LY],
    [Total Sales LY]
)
```

------------------------------------------------------------------------

## Category Growth (Latest Year vs Previous Year)

``` dax
Chart YOY % =
VAR LatestYear =
    MAXX(ALL(Dim_Date), Dim_Date[Year])
RETURN
CALCULATE(
    IF(
        [Total Sales] > 100000 &&
        [Total Sales LY] >= 50000,
        DIVIDE([Total Sales] - [Total Sales LY], [Total Sales LY])
    ),
    Dim_Date[Year] = LatestYear
)
```

------------------------------------------------------------------------

# 🎨 Dashboard UX & Features

## Dynamic Titles

Chart titles update automatically based on filter selections.

Example:

Total Sales by Year and Month - 2018\
Total Sales by Year and Month - All Years

------------------------------------------------------------------------

## Conditional KPI Logic

Year-over-year metrics are shown **only when a single year is selected**
to prevent misleading comparisons.

Example message displayed:

Select single year for YOY %

------------------------------------------------------------------------

## Interactive Navigation

Sidebar navigation allows users to move between pages:

Main\
Category\
Region

------------------------------------------------------------------------

## Cross Filtering

All visuals respond dynamically to slicers:

-   Year
-   Category
-   State

------------------------------------------------------------------------

## Consistent Visual Design

The dashboard follows a structured visual hierarchy:

KPI Overview\
↓\
Trend Analysis\
↓\
Category Insights\
↓\
Regional Insights

Design principles include:

-   consistent color palette
-   grouped containers
-   clean typography
-   intuitive layout

------------------------------------------------------------------------

# 🔍 Key Insights

The dashboard enables stakeholders to quickly identify:

-   high-performing product categories
-   fast-growing categories
-   seasonal sales patterns
-   geographic concentration of revenue
-   regional demand trends

These insights help guide **product strategy, marketing decisions, and
regional expansion planning**.

------------------------------------------------------------------------

# 🛠 Tools & Technologies

-   Power BI
-   Power Query
-   DAX
-   Data Modeling
-   Data Visualization

------------------------------------------------------------------------

# 📷 Additional Dashboard Screenshots

## Executive Overview

![Executive](/images/Main%20all%20years.png)

------------------------------------------------------------------------

## Category Performance

![Category](/images/Category.png)

------------------------------------------------------------------------

## Regional Performance

![Regional](/images/Regional.png)

------------------------------------------------------------------------
## 📂 Dataset

This project uses the **Brazilian E-Commerce Public Dataset by Olist**, which contains real transactional data from a Brazilian e-commerce platform.

The dataset includes information on:

- orders
- customers
- sellers
- products
- payments
- geographic data

Dataset Source: **Kaggle**

Dataset Link:  
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

------------------------------------------------------------------------

# 📌 Conclusion

This project demonstrates how raw transactional data can be transformed
into a **structured analytical model and interactive business
intelligence dashboard**.

By combining:

-   data modeling
-   DAX calculations
-   interactive visualizations
-   thoughtful UX design

the dashboard provides a powerful tool for exploring e-commerce sales
performance and supporting data-driven decision making.
