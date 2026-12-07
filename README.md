# E-Commerce Retail & Return Performance Dashboard (Power BI)

## 📌 Project Overview
An interactive, single-page executive Power BI dashboard analyzing **541,909 transactional records** (Dec 2010 – Dec 2011) for a UK-registered online giftware and wholesale retailer. The project transforms raw, uncleaned invoice data into an actionable business intelligence tool tracking revenue trends, geographic performance, product returns, and RFM customer segments.

## 🎯 Business Questions Answered
1. **Revenue & Seasonality:** How are gross sales, returns, and net revenue trending month-over-month?
2. **Market Performance:** Which domestic and international markets generate the highest revenue?
3. **Product & Return Diagnostics:** Which products drive top-line sales, and which SKUs account for the largest return losses?
4. **Customer Segmentation (RFM):** How is revenue distributed across customer lifecycle tiers (*VIP/Champions*, *Loyal*, *At-Risk*, and *Lost*)?

## 🛠️ Tools & Tech Stack
* **Power BI Desktop:** Interactive dashboard design, cross-filtering, and dynamic slicers
* **Power Query (M):** ETL pipeline, locale date parsing, deduplication, and anomaly filtering
* **DAX (Data Analysis Expressions):** Custom KPI measures, `Calendar` dimension table, and quartile-based `RFM_Summary` segmentation

## 🧹 Data Cleaning & Preparation Pipeline
Before modeling, the raw dataset required several critical cleaning steps in Power Query:
* **Locale Date Standardization:** Resolved `MM/DD/YYYY` vs. `DD/MM/YYYY` parsing errors on `InvoiceDate` and extracted `OrderDate`.
* **Deduplication:** Removed ~5,200 exact duplicate line items.
* **Return Flagging:** Categorized invoices prefixed with `"C"` as `"Return"` and standard invoices as `"Sale"` to separate gross revenue from refund losses.
* **Noise & Fee Removal:** Excluded rows with `UnitPrice <= 0` (inventory write-offs/damages) and filtered out non-merchandise administrative codes (`POST`, `DOT`, `M`, `AMAZONFEE`, `BANK CHARGES`, `CRUK`, `S`, `D`).

## 📊 Key Metrics & Insights
* **Gross Revenue:** `£9.48M`
* **Total Returns:** `£845.36K` (**`8.9%`** Return Rate)
* **Net Revenue:** `£8.64M`
* **Completed Orders:** `~19,000`
* **Key Findings:**
  * Revenue exhibits strong Q4 seasonality, peaking in November driven by wholesale holiday restocking.
  * While the UK dominates overall volume, **Netherlands, EIRE, Germany, and France** represent the strongest international growth markets.
  * Return losses are heavily concentrated in a few bulk-ordered items, highlighting clear targets for return-reduction initiatives.

## 🚀 How to Use
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the **Country** and **Year-Month** dropdown slicers—or click any bar/segment directly—to cross-filter all KPIs and visuals dynamically.
