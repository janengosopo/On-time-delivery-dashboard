# Delivery Performance Dashboard

**Skills:** Power BI · DAX · Power Query · What-if parameters · Star schema modeling · Databricks · SQL

## Project Overview

A Power BI dashboard supporting operations teams in their monthly review of delivery performance. It helps operations managers answer three questions:

1. **Are we hitting our on-time delivery targets?** Tracks on-time rate vs target, with month-over-month and year-over-year tracking.
2. **Where are our weak spots?** Identifies which countries, products, or customers are driving late deliveries.
3. **Where should we focus next month?** A what-if tool to test the impact of focusing on specific customers.

## Dashboard Preview

![Dashboard](Dashboard%20screenshot.png)

### See it in action: what-if scenario

Test the impact of focusing on top problem customers. When we enter the number of customers, we can see how the on-time rate would improve.

![What-if scenario demo](What-If%20panel.gif)

## Insights & Recommendations (2024)

We exceeded our 97% on-time target with a 97.14% rate, but the data points to specific actions for next year.

### 1. We hit our target, but improvement is slowing

We've improved every year (94.24% in 2021 → 97.14% in 2024) and beat the 97% target in 2024. However, the year-over-year improvements are getting smaller, meaning we're approaching the limits of what current operations can deliver.

**Recommendation:** Set the 2025 target at 97.5%, not 98%. Our most recent YoY change is only 0.26%, which suggests further improvement from current operations is hard. We need targeted action on specific weak spots, not just aiming higher overall.

### 2. France is consistently our weakest market

France's on-time rate has been below average every year in our data. The gap to top performers like Canada (97.96% in 2024) is 2.5 percentage points. The consistency of the gap suggests this is a pattern, not bad luck.

**Recommendation:** Review French logistics in Q1 2025 — carrier contracts, warehouse priorities, and customs handling.

### 3. Bikes are the main driver of low performance

Bikes have the lowest on-time rate in every country. Germany × Bikes is the weakest combination in our matrix at 94.52%, with France × Bikes the second lowest at 94.92%.

**Recommendation:** Investigate whether shipping for bikes (size, packaging, carrier choice) is causing late deliveries. Consider piloting a dedicated bike fulfillment process in Germany. If successful, scale to France.

### 4. A few customers carry most of the operational risk

The top 5 customers with the highest number of late deliveries account for around 11% of all late deliveries. Improving these 5 customers to a realistic 97% on-time rate would lift our overall rate from 97.14% to 97.29% (see the What-If panel in the dashboard).

**Recommendation:** Assign these 5 accounts to a dedicated customer success owner with weekly performance reviews and direct help when issues happen.

## How This Dashboard Enables Decisions

The dashboard supports three concrete operations decisions each month:

### 1. Account management priorities

**Decision:** Which customers should the operations and customer success teams focus on this month?
**Where to look:** Customer table, sorted by late delivery revenue. Red cells highlight the customers who need action.

### 2. Where to invest resources

**Decision:** Where should we focus resources next quarter?
**Where to look:** Country × Category matrix. The weakest cells show the country and category combinations that need attention (like Germany × Bikes).

### 3. Realistic improvement modeling

**Decision:** Is targeted customer intervention worth it, and how much improvement would we get?
**Where to look:** What-if panel. Enter the number of customers (from 1 to 20) to see the projected improvement. Helps leadership decide where to focus effort.

## Technical Approach

Data preparation was done in **Databricks**. Data modeling and the final dashboard were built in **Power BI**.

### Data ingestion
Uploaded the raw CSV files into Databricks.

### Data cleaning and preparation (Databricks, SQL)
- Joined the relevant tables (orders, customers, products)
- Added derived columns including `Year`, `Month`, `Delivery_Status`, and `Late_Severity`
- Standardised date formats and removed null values
- Built fact and dimension views in Databricks and connected them to Power BI as a star schema

### Data analysis (Power BI)
Created DAX measures, time-intelligence measures, and what-if parameters.

### Visualisation (Power BI)
Built all dashboard visuals in Power BI. The dashboard allows users to explore on-time performance across year, country, category, and product dimensions.

## Caveats

- Based on the AdventureWorks sample dataset
- Targets, and YoY trends were artificially generated to demonstrate dashboard capabilities, not extracted from real business data
- The 97% target in the what-if scenario is realistic for accounts in this dashboard, but real-world rates vary

## Project Structure

| File / Folder | Description |
|---|---|
| README.md | Main project documentation |
| On-time delivery dashboard.pbix | Power BI dashboard file |
| Dashboard screenshot.png | Dashboard screenshot |
| What-If panel.gif | Animated demo of the what-if scenario |

## How to Use

1. Download the PBIX file from this repository: click **View Raw** → Download
2. Open the file in Power BI Desktop
