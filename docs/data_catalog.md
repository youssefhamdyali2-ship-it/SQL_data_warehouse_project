# Data Catalog

* **Target Audience:** Data Analysts, BI Developers, Data Scientists
* **Platform:** Microsoft SQL Server
* **Object Type:** Virtual Views (`CREATE VIEW`) — real-time query execution over cleansed `silver` tables with no redundant physical storage
* **Data Model:** Star Schema (`fact_sales` surrounded by `dim_customers` and `dim_products`)

---

## 1. `fact_sales`
**Business Purpose:** Captures individual sales order line items at the transaction grain. Use this view to analyze revenue, sales volume, pricing, order trends, and shipping timelines across customers and products.

* **Grain:** One row per product line item within a sales order.
* **Upstream Sources:** `silver.crm_sales_details`, `dim_customers`, `dim_products`

| Column Name | Data Type | Key / Role | Description & Business Rules |
| :--- | :--- | :--- | :--- |
| `order_number` | `NVARCHAR(50)` | Business Key | Unique sales order identifier from CRM (`sls_ord_num`). Multiple rows share an order number if an order contains multiple products. |
| `product_key` | `INT` | Foreign Key | Surrogate key linking to `dim_products.product_key`. |
| `customer_key` | `INT` | Foreign Key | Surrogate key linking to `dim_customers.customer_key`. |
| `order_date` | `DATE` | Attribute | Date the order was placed by the customer. |
| `shipping_date` | `DATE` | Attribute | Date the order was shipped from the warehouse. |
| `due_date` | `DATE` | Attribute | Expected delivery / payment due date. |
| `sales_amount` | `INT` | Measure | Total line-item revenue ($\text{quantity} \times \text{price}$). Invalid/negative values are recalculated in Silver. |
| `quantity` | `INT` | Measure | Number of product units sold in the line item. |
| `price` | `INT` | Measure | Unit selling price at the time of the transaction. |

---

## 2. `dim_customers`
**Business Purpose:** Provides a unified, deduplicated master view of customers by combining core CRM profiles with ERP demographic and geographic attributes.

* **Grain:** One row per unique customer.
* **Upstream Sources:** `silver.crm_cust_info` (primary), `silver.erp_cust_az12`, `silver.erp_loc_a101`

| Column Name | Data Type | Key / Role | Description & Business Rules |
| :--- | :--- | :--- | :--- |
| `customer_key` | `INT` | Primary Key | System-generated surrogate key (`ROW_NUMBER`) used to join with `fact_sales`. |
| `customer_id` | `INT` | Business Key | Internal numeric customer ID from CRM (`cst_id`). |
| `customer_number` | `NVARCHAR(50)` | Business Key | Alphanumeric customer key (`cst_key`) used to bridge CRM and ERP (`cid`). |
| `first_name` | `NVARCHAR(50)` | Attribute | Customer's cleansed first name (trimmed of leading/trailing spaces). |
| `last_name` | `NVARCHAR(50)` | Attribute | Customer's cleansed last name. |
| `country` | `NVARCHAR(50)` | Attribute | Standardized country name sourced from ERP (`erp_loc_a101.cntry`), e.g., `Germany`, `United States`, or `n/a`. |
| `marital_status` | `NVARCHAR(50)` | Attribute | Standardized marital status (`Single`, `Married`, or `n/a`). |
| `gender` | `NVARCHAR(50)` | Attribute | Standardized gender (`Male`, `Female`, or `n/a`). **Rule:** CRM is treated as the master source; ERP gender is used only as a fallback when CRM is `n/a`. |
| `birthdate` | `DATE` | Attribute | Customer's date of birth sourced from ERP (`erp_cust_az12.bdate`). Future/invalid dates are nulled out. |
| `create_date` | `DATE` | Attribute | Date the customer record was created in CRM. |

---

## 3. `dim_products`
**Business Purpose:** Provides a current, enriched product catalog combining CRM product specifications and costing with ERP category hierarchies.

* **Grain:** One row per active product (historical/discontinued versions are filtered out via `prd_end_dt IS NULL`).
* **Upstream Sources:** `silver.crm_prd_info` (primary), `silver.erp_px_cat_g1v2`

| Column Name | Data Type | Key / Role | Description & Business Rules |
| :--- | :--- | :--- | :--- |
| `product_key` | `INT` | Primary Key | System-generated surrogate key (`ROW_NUMBER`) used to join with `fact_sales`. |
| `product_id` | `INT` | Business Key | Internal numeric product ID from CRM (`prd_id`). |
| `product_number` | `NVARCHAR(50)` | Business Key | Standardized product SKU/key (`prd_key`) stripped of the category prefix. |
| `product_name` | `NVARCHAR(50)` | Attribute | Descriptive product name. |
| `category_id` | `NVARCHAR(50)` | Attribute | Extracted category identifier (`cat_id`) linking CRM products to ERP categories. |
| `category` | `NVARCHAR(50)` | Attribute | Top-level product category from ERP (e.g., `Bikes`, `Accessories`, `Clothing`). |
| `subcategory` | `NVARCHAR(50)` | Attribute | Secondary product classification from ERP (e.g., `Mountain Bikes`, `Helmets`). |
| `maintenance` | `NVARCHAR(50)` | Attribute | Maintenance requirement flag (`Yes` / `No`) from ERP. |
| `cost` | `INT` | Attribute | Standard unit product cost (nulls defaulted to `0` in Silver). |
| `product_line` | `NVARCHAR(50)` | Attribute | Expanded product line name (`Mountain`, `Road`, `Touring`, `Other Sales`, or `n/a`). |
| `start_date` | `DATE` | Attribute | Effective start date of the current product version (`prd_start_dt`). |

---

## Quick-Start Join Template for Analysts

```sql
SELECT
    f.order_number,
    f.order_date,
    c.customer_number,
    c.first_name + ' ' + c.last_name AS customer_name,
    c.country,
    p.product_name,
    p.category,
    p.subcategory,
    f.quantity,
    f.price,
    f.sales_amount
FROM fact_sales f
LEFT JOIN dim_customers c
    ON f.customer_key = c.customer_key
LEFT JOIN dim_products p
    ON f.product_key = p.product_key;
```