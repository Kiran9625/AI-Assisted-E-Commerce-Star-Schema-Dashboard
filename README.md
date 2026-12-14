# Vibe Analysis — End-to-End E-Commerce Data Analytics Portfolio Project

An end-to-end Data Analytics & Business Intelligence portfolio project demonstrating the complete workflow from raw e-commerce CSV extracts to a cleaned **Star Schema** analytical model and a self-contained **Interactive Executive Dashboard**.

## 🤖 AI-Assisted Data Analytics Workflow (Built with Gemini AI)

This project demonstrates **AI-Augmented Data Analysis ("Vibe Analysis")**—using **Gemini AI** as an analytical co-pilot to accelerate the end-to-end Business Intelligence lifecycle without sacrificing data-modeling rigor.

Instead of spending hours on manual boilerplate setup, I used structured prompt engineering with Gemini AI to execute and verify every stage of the pipeline:

1. **Automated Data Profiling & Anomaly Detection:** Audited 4 raw CSV tables (`13,409` orders, `2,010` customers, `100` products, `20` regions) to uncover 10 duplicate customer IDs, a truncated record (`O013409`), 9 unparseable dates, 7 negative-quantity returns, and 12 category/sub-category mismatches.
2. **Star-Schema Dimensional Modeling:** Designed and generated clean, normalized star-schema tables (`fact_orders`, `dim_customers`, `dim_products`, `dim_date`) with audit flags (`is_return`, `is_invalid_date`, `is_category_mismatch`) to preserve data lineage.
3. **Business Insight Synthesis:** Queried the cleaned model to identify top revenue SKUs, regional profitability across 5 territories, 24-month seasonality trends, and high-revenue/low-margin leakage products.
4. **Interactive Web Dashboard Development:** Generated a self-contained HTML5/CSS3/Chart.js dashboard (`index.html`) with live Year, Region, and Category slicers deployed on GitHub Pages.

## Business Scenario
An e-commerce company operating across five Indian regions (`North`, `East`, `South`, `West`, `Central`) needed unified visibility into revenue, profitability, product margin leakage, and regional performance across **13,408 transactions** (2024–2025).

## Project Architecture (Star Schema)
* **`data/cleaned/fact_orders.csv`**: 13,408 cleaned order transactions (`order_id`, `order_date`, `customer_id`, `product_id`, `region_id`, `quantity`, `discount`, `sales_amount`, `cost_amount`, `profit`) with data-quality audit flags (`is_return`, `is_invalid_date`, `is_missing_customer_id`, `is_missing_product_id`).
* **`data/cleaned/dim_customers.csv`**: 2,000 deduplicated customer records (`C00001`–`C02000`) after removing 10 duplicate rows and normalizing whitespace.
* **`data/cleaned/dim_products.csv`**: 100 standardized product SKUs across 5 categories (`Clothing`, `Furniture`, `Home & Kitchen`, `Electronics`, `Office Supplies`), flagging 12 category/sub-category mismatches (`is_category_mismatch`).
* **`data/cleaned/dim_date.csv`**: 731 unique calendar dates (`2024-01-01` to `2025-12-31`) with surrogate `date_key` (`YYYYMMDD`), `day`, `month`, `month_name`, `quarter`, and `year`.
* **`index.html` (`vibe_analysis_dashboard.html`)**: Interactive browser-based executive dashboard built with HTML5, CSS3, and Chart.js featuring real-time filters for **Order Year**, **Sales Region**, and **Product Category**.

## Key Analytical Findings
* **Top Revenue Driver:** `Kids Product 98 (P0098)` leads all SKUs with **$458,598.51** in revenue and **$177,227.15** in profit (38.65% margin).
* **Regional Performance:** `North` ($929.4K profit), `East` ($926.1K profit), and `South` ($908.4K profit) generate **76.0%** of total company profit ($3.64M), with `South` achieving the highest regional profit margin (**23.20%**).
* **Margin Watchlist:** High-volume SKUs such as `Cookware Product 89 (P0089)` ($264.6K revenue, **9.71%** margin) and `Mobiles Product 66 (P0066)` ($249.5K revenue, **12.15%** margin) drive top-line sales but dilute net margins.

## How to Run dashboard
Open 'https://kiran9625.github.io/AI-Assisted-E-Commerce-Star-Schema-Dashboard/' directly in web browser.
