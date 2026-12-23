# E-Commerce Sales, Customer & Operations Analytics Dashboard

A comprehensive analytics solution for e-commerce sales, customer behavior, and operations performance using Power BI.

## 📊 Project Overview

This project provides end-to-end analytics for an e-commerce business covering:
- **Sales Performance**: Revenue, orders, profit margins, product performance
- **Customer Analytics**: Segmentation, lifetime value, churn analysis, acquisition channels
- **Operations**: Shipping performance, returns management, payment processing
- **Marketing**: Campaign ROI, channel effectiveness, conversion tracking

## 🗂️ Project Structure

```
├── Sales and Profitable Dashboard.pbix      # Power BI Dashboard (Main deliverable)
├── Sales_and_Profitable_Dashboard_Presentation-v4.pptx  # Executive Presentation
├── E-Commerce_Sales_Customer_Operations_Analytics_RND.docx  # Technical Documentation
└── dataset/
    ├── customers.csv              # 25,000 customer profiles with demographics & segments
    ├── orders.csv                 # 100,000 order records with status & channel
    ├── order_items.csv            # 254,332 line items with revenue & profit
    ├── payments.csv               # 100,000 payment transactions
    ├── products.csv               # 550 product catalog with pricing & categories
    ├── returns.csv                # 12,076 return records with reasons
    ├── shipments.csv              # 89,682 shipment tracking records
    ├── customer_reviews.csv       # 77,531 product reviews with sentiment
    └── marketing_campaigns.csv    # 150 campaign performance records
```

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

## 🔐 Security & Governance

- Row-level security (RLS) can be implemented by: Customer Segment, Region, Role
- Sensitivity labels for PII data (customer names, emails if present)
- Workspace access controls in Power BI Service

## 📚 Documentation

- **Technical Spec**: `E-Commerce_Sales_Customer_Operations_Analytics_RND.docx`
- **Executive Summary**: `Sales_and_Profitable_Dashboard_Presentation-v4.pptx`


