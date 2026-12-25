# 📦 Amazon Marketplace Intelligence, Customer Experience & Supply Chain Analytics (2026)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end data analytics portfolio project analyzing sales trends, customer segments, seller performance, product returns, payment reliability, and logistics operations across **9 relational CSV datasets** and **15,000 synthetic records**. This project transforms raw e-commerce operational data into an executive **6-page interactive Power BI reporting suite** backed by **MySQL** and **DAX**.

---

## 👤 Author & Project Details

| Field | Details |
| :--- | :--- |
| **Author** | HARRISH SELVA S.B |
| **Student / Trainee ID** | AF0536745 |
| **Organization** | ANUDIP FOUNDATION |
| **Role** | DATA ANALYST |
| **Project Title** | Amazon Marketplace Intelligence, Customer Experience & Supply Chain Analytics 2026 |
| **Period Covered** | January 2026 – November 2026 (partial December 2026) |
| **Tech Stack** | MySQL, Power BI, Power Query, DAX |
| **AI Tools Used** | Claude & Microsoft Copilot |

---

## 📌 Project Overview & Problem Statement

* **Company Context:** Amazon (E-commerce, Retail Technology & Logistics).
* **Core Offerings:** Online shopping, cloud computing, digital payments, and logistics services.
* **Problem Statement:** Analyze marketplace operations to identify sales trends, customer behavior, seller performance, payment issues, product returns, and delivery delays—turning raw operational records into actionable business improvements.
* **Dataset Scope:**
  * **9 CSV Files** (Relational multi-table dataset)
  * **15,000 Records** (Inspired by real-world e-commerce operations)
  * **15 Business Questions** answered via SQL & DAX
  * **6 Interactive Report Pages** in Power BI

---

## 📊 Executive Marketplace KPI Snapshot (2026)

| KPI Metric | Value | Operational Context |
| :--- | :---: | :--- |
| **Total Revenue** | `₹10.15M` | Net revenue across 2026 |
| **Total Orders** | `2,200` | Total orders placed (displayed as `2K` on card) |
| **Average Order Value (AOV)** | `₹4.62K` | Average revenue generated per order |
| **Return Rate** | `40.91%` | 900 total product returns logged |
| **Payment Success Rate** | `83.10%` | 8.50% failed transactions |
| **On-Time Delivery Rate** | `57.74%` | 24.42% delayed shipments; 2.79% lost |
| **Customer Rating (CSAT)** | `3.88 / 5` | Across 2,200 product reviews |
| **Cancellation Rate** | `7.23%` | 159 of 2,200 orders cancelled |

> **Executive Takeaway:** Top-line demand reaches **₹10.15M** across **2,200 orders**, while fulfillment delays (**24.42%**), returns (**40.91% / 900 returns**), and payment failures (**8.50%**) represent the highest-impact operational levers.

---

## 🔍 Key Insights & Findings

### 1. Monthly Order & Revenue Trends
* **Annual Peak (March):** Surged to **171 orders** and **₹10,55,066.35** (₹10.55L)—the highest point of 2026.
* **Mid-Year Wave:** Strong momentum in **July** (168 orders, ₹9.89L) and **August** (152 orders, ₹9.79L).
* **Dip & Recovery:** September dipped to **₹6.07L** (129 orders), recovering strongly in October (**₹8.18L**) and November (**₹9.66L**).
* *Note: December reflects partial data (97 orders, ₹5.77L).*

### 2. Category Revenue & Top Sellers
* **Top Categories:** **Grocery** leads net revenue at **₹14.65L** (14.43% share, 419 orders), closely followed by **Toys** at **₹14.48L** (leading unit volume with 1,248 units), **Beauty** (₹13.67L), and **Home & Kitchen** (₹13.18L).
* **Top Seller:** `S0005` (**BrandOwner**) ranks **#1** with **₹2,16,338.39** in net revenue and a `4.4/5` rating. Overall, *BrandOwner* sellers generate ~₹4M, outperforming *Marketplace* and *SmallBusiness* tiers.

### 3. Customer Segments, Regions & Sales Channels
* **Customer Segments:** **Standard** customers drive **52.33%** of revenue (₹53.13L), **Prime-like** drives **39.08%** (₹39.68L), and **Business** drives **8.59%** (₹8.72L).
* **Regional Balance:** Demand is evenly distributed across India—**South** (20.73%), **West** (20.18%), **East** (19.91%), **North** (19.64%), and **Central** (19.55%).
* **Sales Channels:** **MobileApp** dominates with **63.36%** of orders (1,394 orders), followed by **Website** (31.23%) and **VoiceAssistant** (5.41%).

### 4. Returns, Cancellations & Payment Reliability
* **Top Return Drivers (900 total):** Quality and fulfillment defects account for **51.78%** of all returns:
  * *Damaged Items:* **18.56%** (167)
  * *Changed Mind:* **17.78%** (160)
  * *Wrong Item:* **17.00%** (153)
  * *Late Delivery:* **16.22%** (146)
  * *Size Issue:* **15.33%** (138)
  * *Not As Expected:* **15.11%** (136)
* **Payment Failures:** **8.50%** failure rate (85 failed out of 1,000 transactions). *Wallet* leads payment method usage ahead of Card, NetBanking, UPI, and COD.

### 5. Customer Reviews & Satisfaction
* **Rating Distribution:** **70.36%** of reviews are 4 or 5 stars (`838` 5-star, `710` 4-star, `325` 3-star, `212` 2-star, `115` 1-star).
* **Quality Signal:** *Quality* carries the lowest review aspect rating (**3.78 / 5**) and the highest negative share (**16.43%**).

### 6. Logistics & Delivery Performance
* **On-Time Leaders:** **Amazon-style Logistics** leads at **60.00%** on-time delivery, followed by **Delhivery** (58.60%) and **BlueDart** (58.29%).
* **Lagging Carriers:** **EcomExpress** (56.82% on-time; 29.26% delayed) and **IndiaPost** (55.06% on-time; 28.64% delayed).

---

## 🛠️ Technical Architecture

### 1. Database Design (`MySQL` — `amazon_analytics`)
* **9 Relational Tables:** `Customers`, `Products`, `Sellers`, `Orders`, `OrderItems`, `ProductReviews`, `Returns`, `Shipments`, `Payments`.
* **SQL Concepts Applied:** Primary/Foreign Keys, Joins, CTEs, Window Functions, and Aggregations.
* **Connectivity:** Direct ingestion into Power BI via the MySQL database connector.

### 2. ETL & Data Cleaning (`Power Query`)
* **Deduplication & Null Handling:** Removed ~150 duplicate rows and cleaned ~80 missing `Customer Name` / `Order Date` values.
* **Type Casting & Trimming:** Cast `Order Date` to Date and financial fields to Decimal Number; trimmed extra whitespace.
* **Feature Engineering:** Standardized column names and extracted `Year`, `Month`, and `Quarter` from `Order Date`.

### 3. Data Modeling & DAX (`Star Schema`)
* **Star Schema:** `Orders` fact table linked Many-to-One (single-direction filtering) to `Customers`, `Products`, and `Date Table` dimensions.
* **Core DAX Measures:** `Total Revenue`, `Total Orders`, `Average Order Value`, `Return Percentage`, `Payment Success Rate`, `On-Time Delivery Rate`, and `Average Customer Rating`.

---

## 🖥️ Power BI Dashboard Architecture (6 Pages)

All pages feature interactive slicers for **Order Date**, **Region**, and **Product Category**.

1. **Page 1: Executive Overview** — Headline KPIs, revenue trends, and top-level marketplace health.
2. **Page 2: Customer Segmentation** — Breakdown of Standard, Prime-like, and Business tiers with a regional revenue map.
3. **Page 3: Products & Sellers** — Top product categories by revenue/volume and seller tier performance.
4. **Page 4: Reviews & Satisfaction** — Star rating distribution and category-level satisfaction scores.
5. **Page 5: Returns & Payments** — Six-cause return driver analysis and payment method reliability.
6. **Page 6: Logistics & Delivery** — Regional delivery metrics and carrier on-time/delay benchmarks.

---

## 💡 Business Recommendations to Lift CSAT (> 3.88/5)

1. **Tighten Quality & Packaging Checks:** Add pre-dispatch QC gates and stronger packaging to address the 3.78/5 quality score, Damaged Items (18.56%), and Wrong Items (17.00%).
2. **Cut Late & Lost Shipments:** Shift more shipment volume toward **Amazon-style Logistics** (60.00% on-time) and audit **EcomExpress** and **IndiaPost** to curb the 24.42% delay rate.
3. **Improve Listings & Sizing Guides:** Publish clearer specs, dimensions, and fit guidance to reduce Size Issue (15.33%), Not As Expected (15.11%), and Changed Mind (17.78%) returns.
4. **Fix Checkout & Payment Reliability:** Implement instant retries, backup payment gateways, and a smoother **MobileApp** checkout experience (63.36% of orders) to reduce the 8.50% payment failure rate.

---

## 🚀 How to Use This Repository

1. **Database Setup:** Import the 9 CSV datasets into MySQL under the `amazon_analytics` schema.
2. **Run SQL Queries:** Execute the analytical SQL scripts to explore the 15 business questions.
3. **Open Power BI:** Launch the `.pbix` report file in **Power BI Desktop**, update the MySQL data source credentials, and click **Refresh**.
4. **Explore:** Use the interactive slicers on each of the 6 pages to filter by date, region, and category.

---

## 📄 License

This project is created for educational and portfolio demonstration purposes. Feel free to fork, explore, and adapt it with proper attribution.