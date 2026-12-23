# E-Commerce Sales, Customer & Operations Analytics Dashboard

A comprehensive analytics solution for e-commerce sales, customer behavior, and operations performance using Power BI.

## 📖 Project Overview

This project delivers a complete **E-Commerce Sales, Customer & Operations Analytics Dashboard** built with Power BI to transform raw data into actionable business insights. The solution integrates **9 CSV datasets** totaling ~560,000 rows covering customer profiles, order transactions, product catalog, payments, returns, shipments, product reviews, and marketing campaigns.

The solution is designed to be **stakeholder-ready**, with executive-level visualizations, row-level security (RLS) ready by customer segment/region, and scheduled refresh capability via Power BI Gateway for production deployment.

## ⚠️ Problem Statement

Modern e-commerce businesses face **data fragmentation** — critical operational and customer data scattered across multiple systems (order management, payment gateways, shipping carriers, marketing platforms, review sites) in inconsistent formats. Without a unified analytics layer, leadership struggles to:

- **Measure true profitability** — revenue vs. costs vs. returns vs. discounts across product lines and channels
- **Understand customer behavior** — retention patterns, lifetime value, segmentation, and churn triggers
- **Optimize operations** — delivery performance, return processing, payment success rates by method
- **Evaluate marketing effectiveness** — ROI by campaign, channel attribution, conversion funnels, discount impact
- **Make data-driven decisions** — relying on intuition instead of evidence-based insights from historical data

This project solves those problems by **consolidating fragmented data** into a single Power BI model, providing a **360-degree view** of the e-commerce business, and delivering **interactive, drill-through insights** that replace guesswork with data-backed decision making.

## ✅ What Was Done in This Project

- **Data Ingestion & Integration**: Imported and transformed all 9 raw CSV datasets into Power BI using Power Query, handling data type conversions, date formatting, and column standardization
- **Star Schema Data Model**: Designed a relational data model with fact and dimension tables connected via foreign keys for optimal query performance (details in the Data Model section)
- **DAX Measure Development**: Created 12+ DAX measures covering sales, customer, operations, and marketing KPIs (full list in the Data Model section)
- **Interactive Dashboard Development**: Built a comprehensive Power BI report with multiple pages/sections for Sales & Profitability, Customer Analytics, Operations, and Marketing, featuring charts, tables, slicers, and drill-through capabilities
- **Business Insights Discovery**: Analyzed 25,000+ customers, 100,000+ orders, 254,000+ order items, 150+ marketing campaigns, 12,000+ returns, and 77,000+ reviews to identify key trends, top/bottom performers, segment behaviors, and operational bottlenecks
- **RLS & Deployability**: Established a row-level security (RLS) structure partitionable by Customer Segment, Region, and Role, and configured the solution for Power BI Service publishing with scheduled refresh support via Data Gateway
- **Documentation**: Created technical specification documentation and executive presentation materials detailing data model, measures, and findings

The project delivers a **turnkey analytics solution** that transforms fragmented e-commerce data into a unified, interactive decision-support system, enabling data-driven optimization across sales, marketing, operations, and customer strategy.

## 🗂️ Project Structure & Data Files

```
├── Sales and Profitable Dashboard.pbix                   # Power BI Dashboard (main deliverable)
├── Sales_and_Profitable_Dashboard_Presentation-v4.pptx    # Executive presentation
├── E-Commerce_Sales_Customer_Operations_Analytics_RND.docx # Technical documentation
└── dataset/                                              # 9 source CSV files
```

| File | Rows | Key Columns |
|------|------|-------------|
| `dataset/customers.csv` | 25,000 | customer_id, gender, age, state, city, segment, device, payment method, acquisition channel |
| `dataset/orders.csv` | 100,000 | order_id, customer_id, order_date, status, shipping_method, campaign_id, final_amount |
| `dataset/order_items.csv` | 254,332 | order_item_id, product_id, quantity, unit_price, discount_percentage, item_revenue, item_cost, profit |
| `dataset/payments.csv` | 100,000 | payment_id, order_id, payment_date, method, status, amount_paid, transaction_fee, refund_amount |
| `dataset/products.csv` | 550 | product_id, product_name, category, subcategory, brand, price, cost_price, rating_average, stock_quantity |
| `dataset/returns.csv` | 12,076 | return_id, order_id, customer_id, product_id, return_reason, refund_amount, return_status |
| `dataset/shipments.csv` | 89,682 | shipment_id, order_id, dispatch_date, expected_delivery_date, actual_delivery_date, delivery_days, delivery_status |
| `dataset/customer_reviews.csv` | 77,531 | review_id, order_id, customer_id, product_id, review_date, rating, review_sentiment, verified_purchase |
| `dataset/marketing_campaigns.csv` | 152 | campaign_id, campaign_name, channel, dates, target_segment, discount_percentage, conversions, revenue_generated |

## 📈 Dashboard Features

### Sales & Profitability
- Revenue trends (daily, weekly, monthly, yearly)
- Profit margins by product, category, channel
- Top/bottom performing products
- Seasonal patterns and forecasting

### Customer Analytics
- RFM segmentation (Recency, Frequency, Monetary)
- Customer Lifetime Value (CLV) modeling
- Churn prediction and retention cohorts
- Acquisition channel performance
- Loyalty tier analysis (Bronze, Silver, Gold, Platinum)

### Operations
- Order fulfillment rates and delivery times
- Shipping method performance (Economy, Standard, Next-Day)
- Return rate analysis by product/category/reason
- Payment success/failure rates by method

### Marketing
- Campaign ROI tracking
- Channel attribution (Organic, Paid Social, Email, SMS, Affiliate)
- Conversion funnel analysis
- Discount effectiveness

## 🛠️ Data Model

The Power BI model follows a star schema:
- **Fact Tables**: Orders, Order Items, Payments, Returns, Shipments, Reviews
- **Dimension Tables**: Customers, Products, Marketing Campaigns
- **Relationships**: One-to-many from dimensions to facts via foreign keys

Key measures include:
- Total Revenue, Total Orders, AOV, Profit Margin
- Customer Count, Repeat Rate, CLV
- Return Rate, On-Time Delivery Rate
- Campaign ROI, ROAS, CAC

## 📋 Requirements

- **Power BI Desktop** (latest) - for viewing/editing .pbix
- **Power BI Pro/Premium license** - for publishing to Power BI Service
- **Git** - for version control (optional but recommended)

## 🔧 Local Development

1. Clone repository
2. Open `Sales and Profitable Dashboard.pbix` in Power BI Desktop
3. If data source paths changed: **Transform Data** → Update CSV folder path
4. Refresh data to load latest datasets

## 📝 Data Refresh

- **Manual**: Power BI Desktop → Refresh button
- **Scheduled**: Power BI Service → Settings → Scheduled refresh (requires Gateway for on-premise files)
- **Incremental**: Configure incremental refresh policies for large tables (Orders, Order Items)

## 🚀 Deployment

### 📦 Git Repository
- **Remote**: https://github.com/yashodhanchinke/ecommerce-analytics-dashboard
- **Branch**: master
- **Initial commit**: `3daa089` — E-Commerce Analytics Dashboard

### Push Updates to GitHub
```powershell
git add .
git commit -m "Describe your changes"
git push origin master
```

### Publish to Power BI Service
1. Open `Sales and Profitable Dashboard.pbix` in Power BI Desktop
2. Click **Home → Publish** and select your workspace
3. Share with stakeholders via **App**, **Workspace access**, or **Embed**

## 🔐 Security & Governance

- Row-level security (RLS) can be implemented by: Customer Segment, Region, Role
- Sensitivity labels for PII data (customer names, emails if present)
- Workspace access controls in Power BI Service

## 📚 Documentation

- **Technical Spec**: `E-Commerce_Sales_Customer_Operations_Analytics_RND.docx`
- **Executive Summary**: `Sales_and_Profitable_Dashboard_Presentation-v4.pptx`
