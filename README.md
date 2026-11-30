# SQL_data_warehouse_project

Welcome to the **Data Warehouse and Analytics Project** repository!  
This project demonstrates a comprehensive data warehousing and analytics solution, from building a data warehouse to generating actionable insights. Designed as a portfolio project, it highlights industry best practices in data engineering and analytics.

---

## 🎯 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using **SQL Server** to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
* **Data Sources:** Import data from two source systems (**ERP** and **CRM**) provided as CSV files.
* **Data Quality:** Cleanse and resolve data quality issues prior to analysis.
* **Integration:** Combine both sources into a single, user-friendly data model designed for analytical queries.
* **Scope:** Focus on the latest dataset only; historization of data is not required.
* **Documentation:** Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

## 🏗️ Data Architecture

The data architecture follows the **Medallion Architecture** framework to ensure data quality, traceability, and analytical readiness:

1. **Bronze Layer (Raw Ingestion):**
   * Stores raw, untransformed copies of source CSV files from **CRM** and **ERP** systems.
   * **Object Type:** Tables
   * **Load Strategy:** Batch processing using Full Load (`Truncate & Insert`).

2. **Silver Layer (Cleansed & Standardized):**
   * Applies data cleansing, standardization, normalization, enrichment, and derived columns to resolve data quality issues prior to analysis.
   * **Object Type:** Tables
   * **Load Strategy:** Batch processing using Full Load (`Truncate & Insert`).

3. **Gold Layer (Business-Ready Analytical Model):**
   * Integrates CRM and ERP entities into a user-friendly **Star Schema** (`fact_sales`, `dim_customers`, `dim_products`) focusing on the latest active dataset for analytical queries, BI reporting, and machine learning.
   * **Object Type:** Virtual Views (`CREATE VIEW`) — real-time execution with no redundant storage.

---

## 🔄 Data Flow & Lineage

Data flows from flat CSV files in source folders through the three warehouse layers:

* **CRM Sources:**
  * `crm_sales_details` $\rightarrow$ `bronze.crm_sales_details` $\rightarrow$ `silver.crm_sales_details` $\rightarrow$ `gold.fact_sales`
  * `crm_cust_info` $\rightarrow$ `bronze.crm_cust_info` $\rightarrow$ `silver.crm_cust_info` $\rightarrow$ `gold.dim_customers`
  * `crm_prd_info` $\rightarrow$ `bronze.crm_prd_info` $\rightarrow$ `silver.crm_prd_info` $\rightarrow$ `gold.dim_products`

* **ERP Sources:**
  * `erp_cust_az12` $\rightarrow$ `bronze.erp_cust_az12` $\rightarrow$ `silver.erp_cust_az12` $\rightarrow$ `gold.dim_customers`
  * `erp_loc_a101` $\rightarrow$ `bronze.erp_loc_a101` $\rightarrow$ `silver.erp_loc_a101` $\rightarrow$ `gold.dim_customers`
  * `erp_px_cat_g1v2` $\rightarrow$ `bronze.erp_px_cat_g1v2` $\rightarrow$ `silver.erp_px_cat_g1v2` $\rightarrow$ `gold.dim_products`

### Entity Integration Rules
* **Customer Integration:** Links CRM sales to customer profiles via `cst_id`, and bridges CRM customers to ERP demographics and location data using `cst_key = cid`.
* **Product Integration:** Links CRM sales to product records via `prd_key`, and enriches active products with ERP category hierarchies by mapping extracted category IDs to `erp_px_cat_g1v2.id`.

---

## 📂 Repository Structure

```text
├── datasets/                   # Raw source CSV files
│   ├── source_crm/             # CRM extracts (sales, customers, products)
│   └── source_erp/             # ERP extracts (demographics, locations, categories)
├── docs/                       # Architecture diagrams and documentation
│   ├── data_architecture.png   # High-level Medallion architecture diagram
│   ├── data_flow.png           # End-to-end table lineage diagram
│   ├── data_integration.png    # Entity-relationship & key mapping diagram
│   └── data_catalog.md         # Analytical Data Catalog for business & analytics teams
├── scripts/                    # SQL Server DDL and ETL stored procedures
│   ├── init_database.sql       # Creates database and bronze/silver/gold schemas
│   ├── bronze/                 # DDL and bulk-load scripts for Bronze tables
│   ├── silver/                 # DDL and transformation procedures for Silver tables
│   └── gold/                   # DDL scripts creating Gold Star Schema views
├── tests/                      # Data quality and integrity validation scripts
└── README.md                   # Project overview, requirements, and setup guide
```

---

## 📊 Analytical Star Schema (Data Catalog Summary)

Full column-level metadata, data types, and business rules are documented in [`docs/data_catalog.md`](docs/data_catalog.md) to support both business stakeholders and analytics teams.

| View Name | Role | Grain | Description |
| :--- | :--- | :--- | :--- |
| `fact_sales` | Fact | One row per product line item in an order | Transactional sales measures (`sales_amount`, `quantity`, `price`) and order/shipping dates. |
| `dim_customers` | Dimension | One row per unique customer | Unified customer profile combining CRM contact details with ERP demographics and country. |
| `dim_products` | Dimension | One row per active product | Latest product catalog enriched with ERP categories, subcategories, and maintenance flags. |

---

## 🚀 Getting Started

### Prerequisites
* **Microsoft SQL Server** (Express, Developer, or Enterprise Edition)
* **SQL Server Management Studio (SSMS)** or **Azure Data Studio**

### Installation & Execution Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/<your-username>/SQL_data_warehouse_project.git
   cd SQL_data_warehouse_project
   ```

2. **Initialize the Database:**
   * Open and execute `scripts/init_database.sql` in SSMS to create the Data Warehouse database and the `bronze`, `silver`, and `gold` schemas.

3. **Build & Load the Bronze Layer:**
   * Run the Bronze DDL scripts to create raw tables.
   * Update the CSV file paths in the Bronze load procedure to match your local `datasets/` directory, then execute the load procedure.

4. **Build & Load the Silver Layer:**
   * Run the Silver DDL scripts and execute the Silver transformation stored procedure to cleanse, standardize, and deduplicate the data.

5. **Create Gold Views:**
   * Run the Gold DDL scripts to create the `fact_sales`, `dim_customers`, and `dim_products` views.

6. **Verify Data Quality:**
   * Execute the validation queries in `tests/` to verify referential integrity, primary key uniqueness, and business rule compliance.

---

## 🔍 Sample Analytical Query

```sql
SELECT
    c.country,
    p.category,
    COUNT(DISTINCT f.order_number) AS total_orders,
    SUM(f.quantity) AS total_units_sold,
    SUM(f.sales_amount) AS total_revenue
FROM gold.fact_sales f
LEFT JOIN gold.dim_customers c
    ON f.customer_key = c.customer_key
LEFT JOIN gold.dim_products p
    ON f.product_key = p.product_key
GROUP BY
    c.country,
    p.category
ORDER BY
    total_revenue DESC;
```

---

## 🛠️ Tech Stack
* **Database Engine:** Microsoft SQL Server (T-SQL)
* **Data Modeling:** Star Schema / Dimensional Modeling
* **Architecture:** Medallion Architecture (Bronze, Silver, Gold)
* **BI & Consumption:** Power BI, Tableau, Ad-Hoc SQL, Machine Learning

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
