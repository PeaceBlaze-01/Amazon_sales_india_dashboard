# Amazon India Sales Dashboard

**Student:** Nishu Mishra |  **Tool used:** Microsoft Excel

## 1. Project overview
High sales figures can hide revenue leakage when orders are cancelled or returned across categories, fulfillment channels, and months. This dashboard helps business managers and operations stakeholders evaluate sales, profit, order volume, and potential revenue loss across states, payment methods, and fulfillment modes to support data-driven decisions.

## 2. Dataset
* **Rows and columns:** Up to 1,40,014 rows and 14 columns (after adding the new month/per-month field to the original 13 columns: `Order Date`, `Product Category`, `Product Name`, `Sales Amount`, `Profit`, `Order ID`, `Order Status`, `Payment Method`, `Fulfilment Method`, `State`, `Units Sold`, `Return and Cancellation Details`, plus the new month field; verify exact row count in your raw data table before submitting).
* **Date range:** Jan 2024 to Aug 2026.
* **What the brief asked for:** Analyzing overall sales, profit, orders, product performance, and customer order trends, while tracking profitable categories, cancelled and returned orders, and performance across states, payment methods, and fulfillment methods.

## 3. Data preparation
* **Checks done:** Checked the dataset for missing values and duplicate records, and verified data types and date formats.
* **Fields I created:** Added a new month / per-month field (`Month-Year` / month column) to track monthly performance cleanly.
* **How I treated cancelled and returned orders:** Analyzed cancelled and returned orders separately from completed/overall figures so that revenue leakage and order fulfillment issues are visible rather than masked by gross top-line sales.

## 4. KPI definitions
* **Total Sales =** Sum of all sales amounts across orders (`₹15.58 Cr` in the current view; Average Sales per order = `Total Sales / Unique Order IDs` = `₹15,579` across `10,000` orders and `24,926` units sold).
* **Profit Margin % =** `(Total Profit / Total Sales) × 100` (`Total Profit = ₹3.32 Cr`, `Profit Margin % = 21.3%`).
* **Return Rate % =** `(Returned Orders / Total Orders) × 100` *(Add exact Return Rate % and Cancellation Rate % from your sheet)*.

## 5. Dashboard preview
![Dashboard](dashboard-preview.png)

## 6. Key findings
1. **Top-line scale vs. margin cushion:** The business generated approximately **₹15.58 Cr** in total sales and **₹3.32 Cr** in total profits (**21.3%** profit margin) across **10,000** orders and **24,926** units sold (**₹15,579** average order value)—meaning overall volume is strong, while protecting a ~21.3% margin requires keeping post-order losses and fulfillment costs in check.
2. **Monthly shifts signal changing demand and execution:** With the added monthly field, monthly sales and profit trends show fluctuations across periods, indicating that seasonal demand, promotions, or operational shifts affect both revenue and take-home profit.
3. **Category, channel, and regional concentration:** Sales, profit, units sold, and return/cancellation patterns vary across product categories, states, payment methods, and fulfillment modes—pointing to specific pockets where revenue is concentrated or leaking *(Add 1–2 exact category/state/return numbers from your sheet here)*.

## 7. Recommendations
1. **Protect margin in high-return/cancellation pockets:** Because returns and cancellations reduce realized value even when headline sales look strong, audit categories, payment methods, and fulfillment modes with higher return or cancellation rates to cut revenue leakage.
2. **Align inventory and promotions with monthly & regional patterns:** Use the monthly trend alongside state and category performance to plan stock levels and campaigns ahead of peak months, reducing stockouts on top items and excess stock on slower ones.
3. **Monitor unit economics alongside top-line growth:** Track profit margin and order quality alongside sales growth so promotional pushes or high-volume categories do not quietly compress margins.

## 8. How to use the dashboard
* **KPI Cards:** Start at the top to check Total Sales, Total Profits, Profit Margin %, Total Orders, Units Sold, and Average Sales for a quick overview.
* **Slicers and Filters:** Use the Monthly Slicer *(and list any other slicers/filters on your dashboard, such as Category, State, Payment Method, Fulfilment Method, or Order Status)* to filter visuals by period or segment.
* **Trend, Breakdown & Status Visuals:** Review the monthly sales/profit trend, category/product charts, order status/returns/cancellations breakdown, and state/payment/fulfillment visuals, and refresh Pivot Tables whenever source data updates.

## 9. Limitations
* Depends on the accuracy, completeness, and timely refreshing of the source dataset and recorded order status fields.
* Covers historical data (`Jan 2024 – Aug 2026`) and does not forecast future sales.
* Limited to the 14 available columns; does not cover detailed customer-level behavior, customer satisfaction scores, or full cost/expense breakdowns beyond the dataset.
