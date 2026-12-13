# Nykaa Customer Acquisition & Retention Analysis

> **Are we buying customers or building customers?**
> A Power BI project analysing 2,000 new Nykaa customers acquired between June and August 2026, with orders tracked through October 2026.


---

## 1. Project Overview

Beauty e-commerce brands spend heavily on influencers, search ads and deep first-order discounts to win customers. This project analyses which **acquisition channels** and **welcome offers** bring in customers who come back to buy again, so that marketing and discount budgets can be directed where they work best.


## 2. Business Questions

1. What does it cost to acquire a customer (CAC), and how does it differ by channel?
2. What share of new customers place a second order (repeat rate), and which channels deliver the most?
3. Do deeper welcome discounts (40% off) create loyal customers or one-time deal-seekers?
4. Which product categories bring customers back?
5. Do city tier, age group or timing change the picture?

## 3. Repository Contents

| File | Description |
|---|---|
| `Nykaa_Analysis.pbix` | Power BI dashboard (single page, 1920 × 1080) |
| `Nykaa_Dataset.zip` | Source data: `Customers.csv`, `Orders.csv`, `Products.csv`, `Channels.csv` |
| `Nykaa_Project_Report.docx` | Detailed report: problem statement, findings, charts, recommendations |
| `README.md` | This file |

## 4. Dataset

| Table | Rows | Key fields |
|---|---|---|
| **Customers** | 2,000 | Customer ID, First Order Date, City, City Tier, Age Group, Acquisition Channel, Welcome Offer |
| **Orders** | 3,028 | Order ID, Order Date, Customer ID, Product ID, Quantity, Discount %, Order Type (First / Repeat) |
| **Products** | 29 | Product ID, Product Name, Brand, Category, MRP (₹) |
| **Channels** | 4 | Acquisition Channel, Channel Type, Spend Jun–Aug (₹), What the money paid for |

**Relationships:** `Customers[Customer ID]` → `Orders[Customer ID]`, `Products[Product ID]` → `Orders[Product ID]`, and `Channels[Acquisition Channel]` → `Customers[Acquisition Channel]`.

**Coverage:** 19 brands, 5 categories (Makeup, Skincare, Haircare, Bath & Body, Fragrance), 4 channels (Instagram Influencer, Google Ads, Organic, Referral), 3 welcome offers (No Offer, 20% Off, 40% Off).

### Data cleaning
- "Bombay" (2 rows) standardised to **Mumbai**.
- One "Indore" value had a trailing space; trimmed.
- No missing values or duplicate IDs found.

## 5. Dashboard

| Element | Fields | Purpose |
|---|---|---|
| KPI cards (5) | Sales, New Customers, Repeat Customers, Repeat Rate, Customer Acquisition Cost | Headline health of the cohort |
| Column chart | Repeat Rate by Acquisition Channel | Which channels bring customers back |
| Column chart | Repeat Rate by Welcome Offer | Whether discounts create loyalty |
| 100% stacked column | Total Orders by Category and Order Type | Which categories drive repeat purchase |
| Bar chart | CAC by Acquisition Channel | Cost per customer by channel |
| Slicers | City Tier, Brand, Order Date | Interactive filtering |

## 6. Metric Definitions

| Metric | Definition |
|---|---|
| Sales | Σ MRP × Quantity × (1 − Discount %) |
| New Customers | Distinct customers with a first order |
| Repeat Customers | Distinct customers with at least one Repeat Order |
| Repeat Rate | Repeat Customers ÷ New Customers |
| CAC | Channel spend ÷ customers acquired through that channel |
| Cost per repeat customer | Channel spend ÷ repeat customers from that channel |

## 7. Headline Results

| KPI | Value |
|---|---|
| Net sales | ₹21.8 lakh |
| Orders | 3,028 (2,000 first, 1,028 repeat) |
| New customers | 2,000 |
| Repeat customers | 603 |
| Repeat rate | 30.2% |
| Total marketing spend | ₹5.97 lakh |
| Blended CAC | ₹299 |
| Average order value | ₹720 |

## 8. Key Findings

- **The 40% welcome offer performs worst.** Only 15.5% of those customers repeat, versus 45.6% with no offer. They earn ₹777 per customer against ₹1,413, yet take 56% of all discount spend.
- **Referral and Organic are the best channels.** Repeat rates are 39.9% and 35.0%, at CAC of ₹150 and ₹73.
- **Google Ads is the least efficient.** Repeat rate is 21.0% and cost per repeat customer is about ₹1,820, partly because 66% of its customers received the 40% offer.
- **Skincare and Haircare build loyalty.** First-purchase Skincare customers repeat at 40.4%; Fragrance only 19.1%. Skincare accounts for 52% of repeat-order revenue.
- **The repeat window is short.** The median first repeat order arrives 45 days after the first.
- **City tier and age matter little.** Repeat rate stays between 28% and 35% across segments.

| Channel | Customers | Spend (₹) | CAC (₹) | Repeat rate | Cost / repeat customer (₹) |
|---|---:|---:|---:|---:|---:|
| Instagram Influencer | 708 | 3,00,000 | 424 | 30.6% | 1,382 |
| Google Ads | 580 | 2,22,000 | 383 | 21.0% | 1,820 |
| Referral | 303 | 45,450 | 150 | 39.9% | 376 |
| Organic | 409 | 30,000 | 73 | 35.0% | 210 |

## 9. Recommendations

1. Retire the 40% welcome offer; test 20% or a non-price incentive.
2. Scale the Referral programme.
3. Invest in organic content and SEO.
4. Reset Google Ads: stop pairing it with deep discounts and judge it on cost per repeat customer.
5. Lead acquisition with Skincare and Haircare hero products.
6. Build a day-25 to day-70 retention journey.
7. Shift Instagram spend from discount-led to content-led.

## 10. Limitations

- The observation window is short (2 to 5 months), so repeat rate understates lifetime value.
- Welcome offers were not randomly assigned (Google Ads received far more 40% offers), so an A/B test is needed to confirm cause and effect.
- No cost-of-goods data, so results are in revenue, not profit.
- City-level results rest on small samples (60 to 150 customers per city).

## 11. How to Use

1. Unzip `Nykaa_Dataset.zip`.
2. Open `Nykaa_Analysis.pbix` in **Power BI Desktop**.
3. If prompted, update the data source paths (Home → Transform data → Data source settings) to point to your unzipped CSV files.
4. Use the City Tier, Brand and Order Date slicers to explore.

