# Tableau Sales & Customer Dashboards

Two interactive Tableau dashboards that help **sales managers** and **executives** analyze sales performance and customer behavior, with year-over-year comparisons and dynamic filtering.

> 🔗 **Live dashboard:** (https://public.tableau.com:9443/views/Sales-CustomerDashboards/CustomerDashboard?:language=fr-FR&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## Business Context

| | |
|---|---|
| **Requested by** | Sales managers, Executives |
| **Platform** | Tableau |
| **Dashboards** | Sales, Customers |

**Goal:** analyze year-over-year sales performance and trends, and give marketing teams and management a clear view of customer segments, behavior, and loyalty to help improve customer satisfaction.

**Data period:** 2021 to 2023. The year selector lets users switch between years, and every KPI is compared with the previous year (screenshots below show 2023 vs. 2022).

---

## Key Insights (2023 vs. 2022)

| Metric | 2023 | vs. 2022 |
|---|---|---|
| Total Sales | $733K | ▲ 20.4% |
| Total Profit | $93K | ▲ 12.5% |
| Total Quantity | 12K | ▲ 26.8% |
| Total Customers | 693 | ▲ 8.6% |
| Sales per Customer | $1,058 | ▲ 10.8% |
| Total Orders | 1,687 | ▲ 28.3% |

- Sales and quantity grew faster than profit, so profit growth (12.5%) lagged behind sales growth (20.4%).
- Several subcategories (Machines, Envelopes, Fasteners) are flagged as the lowest performers, and Machines and Supplies show negative profit.
- Weekly sales average about $10K and weekly profit about $2K, with the strongest sales weeks concentrated in the second half of the year.
- Most customers placed 1 to 3 orders, with 2 orders being the most common group (196 customers), and very few customers placed 6 or more.

---

## Sales Dashboard

Overview of sales metrics and trends to understand year-over-year performance.

- **KPI Overview:** total sales, profit, and quantity for the current year vs. the previous year
- **Sales Trends:** monthly trend of each KPI (current vs. previous year), with the highest and lowest months highlighted
- **Product Subcategory Comparison:** sales by subcategory for the current and previous year, compared against profit
- **Weekly Trends for Sales & Profit:** weekly values for the current year against the weekly average, with weeks above and below average highlighted

## Customer Dashboard

Overview of customer data, trends, and behavior.

- **KPI Overview:** total customers, sales per customer, and total orders (current vs. previous year)
- **Customer Trends:** monthly trend of each KPI (current vs. previous year), with the highest and lowest months highlighted
- **Customer Distribution by Number of Orders:** how customers are spread by order count, for insight into loyalty and engagement
- **Top 10 Customers by Profit:** ranking with number of orders, current sales, current profit, and last order date

---

## Key Insights (2023 vs. 2022)

**Sales**

| KPI | 2023 | vs. 2022 |
|---|---|---|
| Total Sales | $733K | ▲ 20.4% |
| Total Profit | $93K | ▲ 12.5% |
| Total Quantity | 12K | ▲ 26.8% |

- Phones, Binders, Storage, Copiers, and Accessories lead in sales; Copiers generate the highest profit.
- Machines and Supplies are loss-making; Machines, Envelopes, and Fasteners sold less than in 2022.
- Average weekly values are about $10K in sales and $2K in profit, with sales clearly above average in the second half of the year.

**Customers**

| KPI | 2023 | vs. 2022 |
|---|---|---|
| Total Customers | 693 | ▲ 8.6% |
| Sales per Customer | $1,058 | ▲ 10.8% |
| Total Orders | 1,687 | ▲ 28.3% |

- Most customers placed 2 orders (196), followed by 1 order (177) and 3 orders (154). Only a small group placed 6 or more.
- Orders grew much faster than the customer base (+28.3% vs. +8.6%), pointing to more repeat purchases.

---

## Design & Interactivity

- **Year selection:** explore historical data by choosing any year
- **Navigation:** buttons to move easily between the two dashboards
- **Interactive charts:** click on a chart to filter the rest of the dashboard
- **Filters**
  - Product: category, subcategory
  - Location: region, state, city

---

## Project Workflow

1. **Analyze requirements:** collect requirements, choose the right charts, draw mockups, pick colors
2. **Build the data source:** connect data, create the data model, rename fields and tables, check data types, understand the data
3. **Build charts:** create and test calculated fields, build charts, format (remove gridlines, clean axes and headers, coloring, tooltips)
4. **Build the dashboards:** design a container mockup (main vertical container with title, KPI, and chart horizontal containers, plus a vertical filter container), assemble the charts, format (even distribution, colors, sizing, "Entire View" fit, legends, padding), add filters and dynamic interactions, add icons

## Tools & Skills

Tableau · Data modeling · Calculated fields · Year-over-year analysis · KPI design · Dashboard layout (containers) · Interactive filters and navigation actions

---


## Acknowledgments

Project based on the Tableau Complete Project End-to-End from the **Tableau Ultimate Course** by [Data With Baraa](https://www.youtube.com/watch?v=dahrmqT5GD4&list=PLNcg_FV9n7qZ4Ym8ZriYT6WF8TaC2e_R7).
