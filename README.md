# Regional Sales Performance Dashboard (Power BI)

An interactive two-page Power BI dashboard analyzing three years (2024 to 2026) of multi-region B2B sales, profitability, discounting, and target attainment across India. Built locally in Power BI Desktop using Power Query (M), a Star Schema data model, and custom DAX measures.

## Dashboard Preview

### Executive Overview
![Executive Overview](images/executive_overview.png)

### Regional & Product Deep-Dive
![Regional & Product Deep-Dive](images/regional_product_deep_dive.png)

### Star Schema Data Model
![Data Model](images/data_model_star_schema.png)

## Key Findings (2024 to 2026)

* **Overall Revenue & Target Attainment:** Generated ₹529.58M in net revenue against a ₹519.85M target (101.9% attainment, +₹9.73M variance) with ₹208.38M in gross profit (39.3% gross margin).
* **Regional Concentration & Gaps:** West (107.1% attainment, +₹10.19M) and South (105.8% attainment, +₹8.49M) drove overall target outperformance, while North finished flat (99.9%). East (90.1%) and Central (87.5%) trailed targets by a combined ₹8.76M and carried lower gross margins (~36.0%).
* **Channel Mix:** Direct (₹178M, 33.7%) and Online (₹162M, 30.5%) accounted for 64.2% of total revenue, followed by Partner (₹108M, 20.4%) and Distributor (₹82M, 15.4%).
* **Product Mix vs. Margin Structure:** Hardware drives top-line volume led by WorkStation X1 Mobile Rig (₹76.48M, 14.4% share at 22.1% margin), whereas Cloud & Software SKUs consistently deliver 72% to 75% gross margins across similar 4% to 6% average discount levels.

## Technical Implementation

* **Data Preparation (Power Query):** Cleaned 7,459 raw transaction rows from `Regional_Sales_Data.xlsx` by removing exact duplicate records, standardizing inconsistent casing and whitespace in `OrderStatus` and `SalesChannel`, parsing mixed date formats (`YYYY-MM-DD`, `MM/DD/YYYY`, `DD-MMM-YYYY`), replacing null discounts with `0`, excluding cancelled orders (7,019 active rows), and computing `GrossRevenue`, `NetRevenue`, `TotalCost`, and `FulfillmentDays`.
* **Data Modeling:** Structured as a Star Schema with two fact tables (`Fact_Sales`, `Fact_Targets`) linked via one-to-many single-direction relationships to four dimension tables (`Dim_Date`, `Dim_Product`, `Dim_Region`, `Dim_Customer`) plus a dedicated `_Measures` table.
* **DAX Measures:** Organized into five display folders covering Core Financial KPIs (`Total Revenue`, `Total Cost`, `Gross Profit`, `Gross Margin %`), Target Tracking (`Target Revenue`, `Target Variance`, `Target Attainment %`), Time Intelligence (`Revenue YTD`, `Revenue LY`, `Revenue YoY %`, `Revenue MoM %`), Operational Metrics (`Total Orders`, `Average Order Value`, `Avg Fulfillment Days`), and Ranking (`Product Revenue Rank`, `% of Total Revenue`, `Top 5 Product Revenue`).
* **Interactivity:** Synced dropdown slicers (`Year`, `Region`, `Channel`) across both pages, cross-filtering from regional bars, conditional font formatting on target attainment thresholds, and dynamic tooltips.

## Repository Structure

    regional-sales-performance-powerbi/
    ├── Regional_Sales_Performance_Dashboard.pbix
    ├── Regional_Sales_Data.xlsx
    ├── images/
    │   ├── executive_overview.png
    │   ├── regional_product_deep_dive.png
    │   └── data_model_star_schema.png
    └── README.md

## How to Open Locally

1. Clone or download this repository.
2. Open `Regional_Sales_Performance_Dashboard.pbix` in Power BI Desktop.
3. If refreshing the data source, update the Excel file path under **Transform data** and **Data source settings** to point to your local copy of `Regional_Sales_Data.xlsx`.
