# ApnoMart-Business-Intelligence-Dashboard
## Project Overview
The **ApnoMart Business Intelligence Dashboard** is an interactive 3-page Power BI project designed to analyze sales performance, profitability, and customer segmentation.

This project transforms sales data into meaningful business insights through interactive visualizations, KPI cards, charts, and slicers to support data-driven decision-making.

## Objectives
- Analyze overall sales and profit performance.
- Understand profitability across different regions and product categories.
- Evaluate customer segments and purchasing behavior.
- Analyze payment method preferences.
- Identify business trends and opportunities for improvement.

## Tools & Technologies
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Data Visualization
- Data Analysis

## Dashboard Pages

### 1. Executive Dashboard
- Total Sales
- Total Profit
- Order Count
- Average Profit Margin
- Sales trends by category and region
- Interactive Region Slicer

### 2. Profitability Analysis
- Profit by Region
- Profit by Category
- Discount vs Profit Analysis
- Orders by Payment Method
- Average Profit Margin by Category
- Overall Profit Margin KPI
- Interactive Category Slicer

### 3. Customer Segmentation
- Sales by Customer Segment
- Orders by Customer Segment
- Profit by Customer Segment
- Sales by Payment Method
- Quantity by Category
- Interactive Customer Segment Slicer

## Key Performance Indicator
**Overall Profit Margin: 27.18%**

Calculated using a DAX measure:

```DAX
Profit_Margin_Percentage =
DIVIDE(
    SUM('apnomart-sales-data'[Profit]),
    SUM('apnomart-sales-data'[Sales]),
    0
)
```

## Key Business Insights
1. Analyze sales and profit contributions across regions and product categories.
2. Compare customer segment order volumes and payment method preferences.
3. Evaluate the relationship between discounts and profitability.

## Strategic Recommendation
Implement segment-based pricing and promotional strategies to encourage repeat purchases, control excessive discounts, and improve overall profitability.

## Project Files
- Power BI Dashboard (.pbix)
- Executive Insights Report (.pdf)
- Dashboard Screenshots (.png)

## Conclusion
This project demonstrates how Power BI and DAX can be used to transform business data into interactive dashboards and actionable insights. It supports better understanding of sales performance, profitability, and customer behavior.

## Author
**Harsha K**  
Second-Year B.E. Computer Science and Engineering (AI & ML) Student

## Project Category
Business Intelligence | Data Analytics | Power BI
