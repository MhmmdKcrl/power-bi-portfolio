# Coffee Shop Sales Analytics

An interactive Power BI dashboard developed to explore coffee shop sales performance across stores, cities, customers, payment methods, product categories, and individual products.

The project focuses on transforming transactional data into an interactive business intelligence report that helps users compare sales and profitability across different dimensions.

## Dashboard Preview

![Coffee Shop Sales Analytics Dashboard](Images/coffee-shop-dashboard.png)

## Business Questions

The dashboard is designed to help explore questions such as:

- How do sales and profit vary across stores and cities?
- Which product categories contribute most to profit?
- How do Guest and Member customers compare?
- How do payment methods and product selections relate to sales performance?
- Which products and locations should be examined more closely?

## Key Performance Indicators

The dashboard displays the following headline metrics:

| KPI | Dashboard Value |
|---|---:|
| Total Sales | 16.20K |
| Total Profit | 9.02K |
| Products Sold | 4,158 |
| Minimum Price | $1.80 |
| Maximum Price | $7.00 |
| Discount Sales | 7.30K |
| Coffee Category Sales | 2.84K |
| Downtown Branch Profit | 1.95K |

These are the values shown in the dashboard's current default filter state. Some values are rounded for display.

## Dashboard Analysis

### Store and City Analysis
Compare sales performance across Downtown, Mall, Airport, Old City, and University branches. The city chart shows each city's share of total sales.

### Customer Analysis
Explore the sales split between Guest and Member customers.

### Category and Product Analysis
Review category-level profitability across Sandwich, Cold Drinks, Tea, Coffee, and Bakery, and inspect product-level sales and profit details.

### Interactive Filtering
The report provides slicers for:
- Category
- City
- Customer Type
- Product
- Store
- Payment Method

These filters allow users to explore the report from different business perspectives.

## DAX Practice

The report includes measures for total sales and profit, minimum and maximum price, category- and branch-level calculations, sales share, and a comparison of `SUM` and `SUMX` approaches for sales calculations.

## Data and Tools

- **Power BI Desktop** — dashboard development and visualization
- **DAX** — KPI calculations and analytical measures
- **Excel** — source dataset

The source workbook is included in the `Dataset/` folder as `Coffee_Shop_Dataset.xlsx`. Original dataset provenance and licensing details have not been independently confirmed.

## Repository Structure

```text
Coffee-Shop-Sales-Analytics/
├── README.md
├── Coffee_Shop_Sales_Analytics.pbix
├── Dataset/
│   └── Coffee_Shop_Dataset.xlsx
└── Images/
    ├── coffee-shop-dashboard.png
    └── Coffee Shop Tasks.png
```

## Project Files

- [Power BI Report](Coffee_Shop_Sales_Analytics.pbix)
- [Dataset](Dataset/Coffee_Shop_Dataset.xlsx)
- [Dashboard Screenshot](Images/coffee-shop-dashboard.png)
- [Project Task Reference](Images/Coffee%20Shop%20Tasks.png)

---

This is an independent portfolio project and is not affiliated with any specific coffee shop brand.
