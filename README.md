## Task 1 -Data Inspection

The dataset was successfully imported into Tableau.

### Data Types Verified
- Date Fields: Order Date, Ship Date
- Geographic Fields: State, City
- Categorical Fields: Region, Category, Sub Category, Customer Segment, Ship Mode, Product Name, Customer Id
- Numerical Measures: Sales, Profit, Quantity, Discount, Customer Rating, Delivery Days
- Binary/Flag Fields: No explicit binary fields were identified in the dataset.

### Assumptions
- Order Date is used for time-based analysis.
- Sales and Profit are the primary business measures.
- State and City are used for geographic analysis.
- No missing or invalid data types were observed during import.

# Final README - Executive Sales Dashboard using Tableau

## 1. Business Problem Summary

The objective of this project is to build an interactive executive dashboard that helps business leaders monitor sales performance, profitability, customer segments, regional performance, shipping efficiency, discount impact, and return patterns. The dashboard enables decision-makers to identify trends, compare business performance across different dimensions, and make data-driven decisions.

---

# 2. Dataset Description

* Dataset Name: `dashboard_sales_data.xlsx`
* Tool Used: Tableau Public
* Records include sales transactions with customer, product, region, shipping, and profitability information.

### Important Fields

* Order Date
* Sales
* Profit
* Discount
* Category
* Sub Category
* Customer Segment
* Region
* Ship Mode
* Delivery Days

---

# 3. Tableau Workbook Description

Workbook Name:

`tableau/executive_dashboard.twbx`

The workbook contains:

* Executive Dashboard
* Sales Trend View
* Regional Performance View
* Customer Segment View
* Shipping Performance View
* Discount vs Profit View
* Category Profitability View
* Return Analysis View
* KPI - Total Sales
* KPI - Total Profit
* KPI - Return Rate

---

# 4. Calculated Fields Created

The following calculated fields were created for dashboard analysis:

* Return Flag
* Return Rate
* Shipping Delay Bucket

These calculated fields help analyze return performance and shipping efficiency.

---

# 5. Dashboard Components

The dashboard includes:

* KPI Cards

  * Total Sales
  * Total Profit
  * Return Rate

* Sales Trend (Line Chart)

* Regional Performance (Horizontal Bar Chart)

* Customer Segment Performance (Horizontal Bar Chart)

* Shipping Performance (Horizontal Bar Chart)

* Category/Sub-category Profitability (Stacked Bar Chart)

* Return Analysis (Treemap)

* Discount vs Profit (Scatter Plot)

---

# 6. Filters and Interactions Used

Interactive filters available:

* Customer Segment
* Region
* Ship Mode

Dashboard Interaction:

* Region filter acts across the entire dashboard.
* Customer Segment and Ship Mode filters update all visualizations.
* Users can analyze dashboard metrics dynamically using filter selections.

---

# 7. Key Business Insights

* South region generated the highest sales.
* Home Office customers contributed the highest revenue.
* Technology category delivered the highest overall profit.
* Standard Class shipping handled most deliveries.
* Higher discounts do not always lead to higher profits.
* Furniture Furnishings showed the highest return rate.
* Overall return rate remains relatively low at approximately 4.55%.
* Sales remained stable with periodic fluctuations throughout the observed period.

---

# 8. Dashboard Story Summary

The dashboard presents a complete business performance overview by combining KPIs with interactive visualizations. It connects sales trends, regional performance, profitability, customer behavior, shipping performance, discounts, and return analysis into one executive dashboard. Decision-makers can filter the dashboard dynamically to identify strengths, risks, and improvement opportunities.

---

# 9. Assumptions and Limitations

## Assumptions

* Return Flag was used to calculate Return Rate.
* Average Delivery Days represents shipping performance.
* Dataset accurately represents business transactions.

## Limitations

* Limited historical time period.
* Dashboard does not include forecasting.
* External market factors are not considered.
* Return analysis depends on the available return indicator.

---

# 10. Screenshots Included

The repository includes the following screenshots:

* screenshots/full_dashboard.png
* screenshots/sales_trend_view.png
* screenshots/regional_performance_view.png
* screenshots/category_profitability_view.png
* screenshots/filter_interaction_view.png

---

# Repository Structure

```
PART4_TABLEAU_DASHBOARD/
│
├── data/
│   └── dashboard_sales_data.xlsx
│
├── tableau/
│   └── executive_dashboard.twbx
│
├── outputs/
│   ├── business_insights.md
│   ├── dashboard_story.md
│   └── chart_selection_justification.md
│
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
│
└── README.md
```

---

# Conclusion

This Tableau project demonstrates the use of interactive dashboards to transform raw sales data into meaningful business insights. Through effective visualization design, KPI tracking, interactive filtering, and business storytelling, the dashboard supports executive decision-making and highlights opportunities to improve sales performance, profitability, customer satisfaction, and operational efficiency.
