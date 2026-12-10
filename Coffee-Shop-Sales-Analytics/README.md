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

The report includes KPI cards for:

- Total Sales
- Minimum Price
- Maximum Price
- Products Sold
- Discount Sales
- Total Profit

Values are calculated in the Power BI report and respond to the selected filters.

## Dashboard Analysis

### Store and City Analysis
Compare sales performance across stores and cities to identify differences between locations.

### Customer Analysis
Explore sales by customer type, including Guest and Member customers.

### Category and Product Analysis
Review category-level profitability and inspect product-level sales and profit details.

### Interactive Filtering
The report provides slicers for:
- Category
- City
- Customer Type
- Product
- Store
- Payment Method

These filters allow users to explore the report from different business perspectives.

## Data and Tools

- **Power BI Desktop** — dashboard development and visualization
- **DAX** — KPI calculations and analytical measures
- **Excel** — source dataset

The source workbook is included in the `Dataset/` folder. Original dataset provenance and licensing details have not been independently confirmed.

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
