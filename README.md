# 🎨 Asian Paints -- Sales & Business Intelligence Dashboard

```{=html}
<p align="center">
```
`<strong>`{=html}Power BI \| Sales Analytics \| Regional Insights \|
Product & Dealer Performance`</strong>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
An interactive five-page Power BI dashboard designed to explore sales,
revenue, profit, product performance, regional trends, and dealer
activity.
```{=html}
</p>
```

------------------------------------------------------------------------

## 📌 Project Overview

The **Asian Paints Sales & Business Intelligence Dashboard** brings key
business metrics together in one Power BI report. It is organized into
five analytical pages so users can move from a high-level business
overview to focused regional, product, dealer, and time-based analysis.

The report uses a collection of dimension and fact tables to support
interactive filtering and comparisons across business areas.

### 🎯 Project Objectives

-   Monitor sales, net sales, orders, quantity, and profit.
-   Compare sales performance across regions, states, zones, and cities.
-   Understand product category, subcategory, and product-level
    performance.
-   Review dealer sales, profit, and geographic distribution.
-   Analyze yearly, quarterly, and monthly sales and profit trends.
-   Provide interactive slicers for exploring the report.

------------------------------------------------------------------------

## 🧭 Dashboard Pages

### 1. Executive Overview

**Purpose:** Provide a high-level view of overall business performance.

**Key KPIs** - Total Sales - Total Net Sales - Total Orders - Total
Quantity - Total Profit - Average Order Value

**Visuals** - Monthly Sales Performance - Region-wise Sales
Performance - Customer-wise Sales Contribution - Sales vs Profit
Analysis - Product-level sales comparison

**Slicers** - Date - Region - Product - Customer - Dealer

### 2. Regional Performance

**Purpose:** Compare performance across geographic areas.

**Key KPIs** - Regional Total Sales - Regional Net Sales - Regional
Total Profit - Regional Total Orders - Total Cities

**Visuals** - Region-wise Sales Comparison - State-wise Sales
Performance - Zone-wise Profit Analysis - City-wise Sales Performance

**Slicers** - Region - Zone - State - City - Date

### 3. Product Analytics

**Purpose:** Explore the product portfolio and sales contribution.

**Key KPIs** - Total Products - Total Categories - Total Subcategories -
Product Total Sales

**Visuals** - Category-wise Sales Analysis - Subcategory-wise Sales
Contribution - Top 10 Products by Sales - Category-wise Product
Distribution - Category-wise Profit Analysis

**Slicers** - Product Category - Subcategory - Product Name - Date

### 4. Dealer Performance

**Purpose:** Review dealer activity, sales, profitability, and location
distribution.

**Key KPIs** - Total Dealers - Dealer Total Sales - Dealer Net Sales -
Dealer Total Profit - Dealer Total Orders

**Visuals** - Dealer-wise Sales Performance - Dealer Sales Gauge -
City-wise Dealer Distribution - Dealer-wise Profit Analysis

**Slicers** - Dealer Name - City - State - Date

> **Gauge note:** The current gauge uses Dealer Net Sales as its
> comparison/target value. This is not a separately sourced sales
> target. Replace it with an actual dealer target measure if a target
> dataset becomes available.

### 5. Trends & Executive Summary

**Purpose:** Summarize performance over time and compare sales and
profit trends.

**Key KPIs** - Executive Total Sales - Executive Total Profit -
Executive Total Orders - Executive Total Quantity - Executive Average
Order Value

**Visuals** - Year-wise Sales Growth Trend - Quarter-wise Sales
Performance - Monthly Profit Trend - Monthly Sales vs Profit
Comparison - Year-wise Profit Contribution

**Slicers** - Year - Quarter - Month - Region

------------------------------------------------------------------------

## 🗂️ Dataset Inventory

The project contains the following 11 datasets:

  ------------------------------------------------------------------------
                            \# Dataset               Role / Usage
  ---------------------------- --------------------- ---------------------
                             1 `DimCustomer`         Customer attributes
                                                     and customer-level
                                                     analysis

                             2 `DimDate`             Date, month, quarter,
                                                     and year analysis

                             3 `DimDealer`           Dealer name and
                                                     dealer location
                                                     analysis

                             4 `DimProduct`          Product, category,
                                                     and subcategory
                                                     analysis

                             5 `DimRegion`           Region, zone, state,
                                                     and city analysis

                             6 `FactDealerVisit`     Dealer visit activity

                             7 `FactInventory`       Inventory-related
                                                     analysis

                             8 `FactSales`           Sales, order,
                                                     quantity, cost,
                                                     discount, and profit
                                                     metrics

                             9 `FactSalary`          Salary-related data

                            10 `MarketingCampign`    Marketing campaign
                                                     data (dataset name as
                                                     supplied)

                            11 `ProductCostMaster`   Product cost
                                                     reference data
  ------------------------------------------------------------------------

### Project Explaination Video Link:

[Asian_Paint](https://drive.google.com/file/d/1QDRJ6IMxxsJoI3FgjG9GzZBWYNQKI0JQ/view?usp=sharing)

### Main Fields Used in the Report

**FactSales** - `costamount` - `customerID` - `datekey` - `dealerID` -
`Discountamount` - `invoiceID` - `Netsales` - `productID` -
`profitamount` - `quantity` - `regionID` - `salesamount`

**DimProduct** - `productID` - `productName` - `category` -
`subcategory`

**DimDealer** - `dealerID` - `dealerName` - `city` - `state`

**DimRegion** - `city` - `region` - `regionID` - `state` - `zone`

**DimDate** - `datekey` - `date` - `month` - `monthname` - `quarter` -
`year`

**Note:** The inventory, dealer visit, salary, marketing campaign, and
product cost tables are included in the source dataset collection. The
five dashboard pages shown here focus primarily on the sales and
dimension tables listed in the page descriptions.

------------------------------------------------------------------------

## 🔗 Data Model & Relationship Flow

The report is designed around `FactSales` as the central sales fact
table, with dimension tables providing descriptive attributes for
filtering and grouping.

``` mermaid
flowchart TD
    A[DimDate] -->|datekey| F[(FactSales)]
    B[DimCustomer] -->|customerID| F
    C[DimDealer] -->|dealerID| F
    D[DimProduct] -->|productID| F
    E[DimRegion] -->|regionID| F

    F --> G[Sales & Revenue Analysis]
    F --> H[Profit & Cost Analysis]
    F --> I[Order & Quantity Analysis]

    G --> J[Executive Overview]
    G --> K[Regional Performance]
    G --> L[Product Analytics]
    G --> M[Dealer Performance]
    G --> N[Trends & Executive Summary]
```

**Relationship checks before publishing** - Confirm each dimension key
has unique values on the **one** side. - Confirm the corresponding
`FactSales` key is on the **many** side. - Use active relationships
where appropriate. - Check that slicers filter the intended visuals. -
Verify that product, dealer, customer, and region charts change when
their related slicers are selected.

------------------------------------------------------------------------

## 🔄 Dashboard Navigation Flowchart

``` mermaid
flowchart TD
    S([Start]) --> O[Executive Overview]
    O --> R[Regional Performance]
    O --> P[Product Analytics]
    O --> D[Dealer Performance]
    O --> T[Trends & Executive Summary]

    R --> R1[Compare region, state, zone, and city]
    P --> P1[Analyze category, subcategory, and products]
    D --> D1[Review dealer sales, profit, and locations]
    T --> T1[Compare yearly, quarterly, and monthly trends]

    R1 --> E([Business Insights])
    P1 --> E
    D1 --> E
    T1 --> E
```

------------------------------------------------------------------------

## 🧮 DAX Measures

The following measures were created for the report. Similar measures are
grouped by their dashboard purpose.

### Core Sales Measures

``` dax
Total Sales =
SUM(FactSales[salesamount])
```

``` dax
Total Net Sales =
SUM(FactSales[Netsales])
```

``` dax
Total Orders =
DISTINCTCOUNT(FactSales[invoiceID])
```

``` dax
Total Quantity =
SUM(FactSales[quantity])
```

``` dax
Total Profit =
SUM(FactSales[profitamount])
```

``` dax
Total Discount =
SUM(FactSales[Discountamount])
```

``` dax
Total Cost =
SUM(FactSales[costamount])
```

``` dax
Average Order Value =
DIVIDE([Total Net Sales], [Total Orders], 0)
```

### Product Measures

``` dax
Total Products =
DISTINCTCOUNT(DimProduct[productID])
```

``` dax
Total Categories =
DISTINCTCOUNT(DimProduct[category])
```

``` dax
Total Subcategories =
DISTINCTCOUNT(DimProduct[subcategory])
```

``` dax
Product Total Sales =
SUM(FactSales[salesamount])
```

### Dealer Measures

``` dax
Total Dealers =
DISTINCTCOUNT(DimDealer[dealerID])
```

``` dax
Dealer Total Sales =
SUM(FactSales[salesamount])
```

``` dax
Dealer Net Sales =
SUM(FactSales[Netsales])
```

``` dax
Dealer Total Profit =
SUM(FactSales[profitamount])
```

``` dax
Dealer Total Orders =
DISTINCTCOUNT(FactSales[invoiceID])
```

### Regional Measures

``` dax
Regional Total Sales =
SUM(FactSales[salesamount])
```

``` dax
Regional Net Sales =
SUM(FactSales[Netsales])
```

``` dax
Regional Total Profit =
SUM(FactSales[profitamount])
```

``` dax
Regional Total Orders =
DISTINCTCOUNT(FactSales[invoiceID])
```

``` dax
Regional Total Quantity =
SUM(FactSales[quantity])
```

``` dax
Total Cities =
DISTINCTCOUNT(DimRegion[city])
```

### Executive Summary Measures

``` dax
Executive Total Sales =
SUM(FactSales[salesamount])
```

``` dax
Executive Total Profit =
SUM(FactSales[profitamount])
```

``` dax
Executive Total Orders =
DISTINCTCOUNT(FactSales[invoiceID])
```

``` dax
Executive Total Quantity =
SUM(FactSales[quantity])
```

``` dax
Executive Average Order Value =
DIVIDE(
    [Executive Total Sales],
    [Executive Total Orders],
    0
)
```

------------------------------------------------------------------------

## 🛠️ Tools & Technologies

-   **Microsoft Power BI Desktop** -- Dashboard development and
    visualization
-   **Power Query** -- Data import and transformation
-   **DAX** -- Measures and calculations
-   **CSV / Tabular datasets** -- Source data

------------------------------------------------------------------------

## 📊 Key Analytical Areas

  -----------------------------------------------------------------------
  Area                                Questions the Dashboard Helps
                                      Explore
  ----------------------------------- -----------------------------------
  Sales                               How much sales and net sales were
                                      generated?

  Orders                              How many distinct invoices were
                                      recorded?

  Profit                              How does profit vary across
                                      categories and regions?

  Geography                           Which regions, states, zones, and
                                      cities contribute to sales?

  Products                            Which categories, subcategories,
                                      and products contribute to sales?

  Dealers                             How are sales and profit
                                      distributed across dealers and
                                      locations?

  Time                                How do sales and profit change
                                      across years, quarters, and months?
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## ✅ Validation & Improvement Checklist

Before using the report for business decisions, validate the following:

-   [ ] Confirm all dimension-to-fact relationships are active and use
    the correct keys.
-   [ ] Confirm `DimDate[datekey]` relates correctly to
    `FactSales[datekey]`.
-   [ ] Sort `DimDate[monthname]` by `DimDate[month]` so months appear
    in calendar order.
-   [ ] Check that year and quarter visuals show the correct
    chronological order.
-   [ ] Verify that category, product, dealer, customer, and region
    filters change the relevant sales and profit values.
-   [ ] Check Top 10 product filtering and confirm the ranking is based
    on `[Product Total Sales]`.
-   [ ] Use an actual target measure for the dealer gauge if target data
    is available.
-   [ ] Reconcile KPI totals against the source data before publishing.

------------------------------------------------------------------------

## 🚀 How to Use

1.  Open the `.pbix` file in Power BI Desktop.
2.  Refresh the source data if required.
3.  Confirm that all model relationships are active.
4.  Select a dashboard page from the report tabs.
5.  Use slicers to filter by date, region, product, customer, dealer,
    city, state, year, or quarter.
6.  Hover over visuals to inspect available tooltips.
7.  Clear slicers to return to the full dataset view.


## 📊 Power BI Dashboard

🔗 [View Asian_paints Power BI Dashboard](https://drive.google.com/file/d/1ykQhEVFPYViVLSLp3ZkibtVQjx1n-xzz/view?usp=sharing)

------------------------------------------------------------------------

## 👤 Author

**Armin Khareghat**

------------------------------------------------------------------------

## ⭐ Acknowledgement

This project was created as a Power BI data analytics dashboard project
to practice data modeling, DAX calculations, interactive reporting, and
business performance analysis.

If you find this project useful, feel free to ⭐ the repository.
