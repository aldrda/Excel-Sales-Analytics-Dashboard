# Excel-Sales-Analytics-Dashboard


Project Overview

This project is an interactive Sales Analytics Dashboard built with Microsoft Excel and Power Pivot.

The goal was to transform raw sales data into a structured analytical model that provides clear insights into sales performance, profitability, discounts, shipping costs, and business trends.

The project also includes a Business Scenario Simulator (What-If Analysis) that allows users to change key business assumptions and evaluate their potential impact on sales and profitability.

---

Tools & Technologies

- Microsoft Excel
- Power Pivot
- DAX
- PivotTables
- PivotCharts
- Slicers
- Data Modeling
- What-If Analysis

---

Dataset

The dataset contains sales transaction information including:

- Order ID
- Order Date
- Order Priority
- Order Quantity
- Sales
- Discount
- Ship Mode
- Profit
- Unit Price
- Shipping Cost
- Customer Name
- Province
- Region
- Customer Segment
- Product Category
- Product Sub-Category
- Product Base Margin
- Ship Date

---

Data Model

The project uses a Power Pivot data model built around:

- "SalesData"
- "DateTable"

The Date Table supports time-based analysis and allows the dashboards to analyze performance across different periods.

Additional disconnected scenario tables were created for the What-If analysis:

- "SalesScenario"
- "DiscountScenario"
- "ShippingScenario"

These tables are controlled through interactive Slicers and are used as scenario inputs rather than being directly related to the sales fact table.

---

Key Analysis

The dashboards focus on several important business metrics, including:

- Total Sales
- Total Profit
- Profit Margin
- Total Discount
- Total Shipping Cost
- Sales trends
- Profit performance
- Product performance
- Regional performance
- Customer segment performance
- Category and sub-category performance

---

Business Scenario Simulator

A major feature of the project is the What-If Business Scenario Simulator.

Users can change three assumptions:

1. Sales Change %

The user can simulate an increase or decrease in sales.

2. Discount Change %

The user can evaluate how changes in discount levels may affect the business.

3. Shipping Cost Change %

The user can simulate increases or decreases in shipping costs.

The selected assumptions are processed through Power Pivot measures and used to calculate scenario outcomes.

---

Scenario Outputs

The model calculates:

- Scenario Sales
- Scenario Discount
- Scenario Shipping Cost
- Scenario Profit
- Scenario Profit Margin
- Profit Change
- Profit Change %

This allows users to compare current performance with potential scenario outcomes.

---

Example

If current sales are:

"3,063,611.08"

and the user selects:

"Sales Change = +10%"

the model calculates:

"Scenario Sales = 3,369,972.19"

The result updates dynamically through the dashboard based on the selected assumptions.

---

Dashboard Interaction

The dashboard combines:

- KPI Cards
- PivotTables
- PivotCharts
- Slicers
- Power Pivot Measures
- Interactive What-If controls

The What-If section follows this workflow:

Business Assumption → DAX Calculation → Scenario Result → Performance Comparison

---

📸 Dashboard Screenshot

<!-- Add additional dashboard screenshots here -->Main Dashboard

"Main Dashboard" (Excel-Sales-Dashboard.png)

---

🎬 Video Demonstration

The project demonstration shows:

- Dashboard navigation
- Interactive Slicers
- KPI updates
- PivotTable analysis
- What-If Scenario Simulator
- Dynamic scenario calculations

Demo Video:
https://lnkd.in/p/eSBHJZcs 
---

📥 Download the Project

The complete Excel workbook is available here:

"Download Excel Sales Analytics Dashboard" (Excel-Sales-Analytics-Dashboard.xlsx)

«Make sure the Excel file is uploaded to the specified folder before using this link.»

---

Key Learning Outcomes

This project helped strengthen my practical experience with:

- Data modeling in Power Pivot
- DAX measure development
- Building relationships between tables
- Date-based analysis
- KPI design
- Interactive Excel dashboards
- Scenario analysis
- Business-oriented data storytelling
- Turning historical reporting into decision-support analysis

---

Project Objective

The objective was not simply to create an attractive dashboard, but to build an analytical solution that answers both:

What happened?

and

What could happen if business assumptions change?

This makes the project a combination of descriptive analysis and scenario-based decision support.

---
Author

Aldrda

Data Analyst | Excel | Power Pivot | SQL | Python | Power BI | Tableau
