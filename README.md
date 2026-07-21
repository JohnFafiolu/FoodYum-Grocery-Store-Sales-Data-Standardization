# FoodYum Grocery Store Sales & Data Standardization

## 📌 The Business Problem
FoodYum, a US-based grocery store chain, is navigating rising global food costs. To maintain a broad customer base, the executive team needs to ensure they are stocking products across all categories (Produce, Meat, Dairy, Bakery, Snacks) at a wide range of price points. However, before a reliable pricing strategy analysis can occur, a massive 2022 system bug and inconsistent data entry practices required a complete overhaul and standardization of the product database.

## 🗃️ Data Dictionary
The raw data is stored in the `products` table. Below is the schema and the standardization criteria required for the analysis:

| Column | Data Type | Cleaning Criteria |
| :--- | :--- | :--- |
| `product_id` | Nominal | Unique identifier. No missing values. |
| `product_type` | Nominal | Produce, Meat, Dairy, Bakery, Snacks. Missing replaced with "Unknown". |
| `brand` | Nominal | Missing values (`'-'`) replaced with "Unknown". |
| `weight` | Continuous | Extracted numeric value in grams, rounded to 2 decimal places. |
| `price` | Continuous | Sold price in USD, rounded to 2 decimal places. |
| `average_units_sold` | Discrete | Average monthly units sold. |
| `year_added` | Nominal | Year added to stock. Missing values imputed to `2022` due to a system bug. |
| `stock_location` | Nominal | Origin warehouse (A, B, C, D) standardized to uppercase. |

## 🛠️ Tools & Techniques
*   **SQL Dialect:** PostgreSQL 
*   **Techniques:** Data Cleaning, String Manipulation (`SPLIT_PART`, `UPPER`), Type Casting (`::numeric`), Conditional Logic (`CASE WHEN`), Mathematical Rounding.
*   **Environment:** DataCamp Workspace 

## 🔬 Methodology
To prepare the dataset for pricing analysis, I engineered a comprehensive data cleaning query:
1.  **System Bug Identification:** Executed a targeted query to isolate records impacted by the 2022 database failure, identifying exactly 170 products missing their `year_added` timestamp.
2.  **String Parsing & Type Casting:** The `weight` column contained inconsistent string characters alongside numbers. I utilized `SPLIT_PART` to isolate the numeric values and cast them to continuous floats for accurate mathematical aggregation.
3.  **Conditional Imputation:** Deployed `CASE WHEN` statements to clean rogue characters (like `-` in the brand column) and impute default values based on the business logic rules.
4.  **Format Standardization:** Standardized string formats using `UPPER()` on warehouse locations to prevent fragmented grouping in future categorical analysis.

## 💡 Key Insights & Findings
1.  **System Vulnerability:** The 2022 database bug affected 170 distinct products, meaning any historical pricing analysis run prior to this cleaning effort would have excluded a significant portion of the inventory, leading to skewed insights.
2.  **Data Integrity Risks:** The presence of text strings within the `weight` column indicates a lack of input validation at the warehouse level, which breaks automated reporting pipelines.

## 🚀 Strategic Recommendations
*   **Implement Database Constraints:** To prevent future data fragmentation, IT should implement `NOT NULL` constraints on the `year_added` attribute and restrict the `weight` column to accept only numeric datatypes at the entry level.
*   **Proceed with Pricing Stratification:** With a fully standardized and reliable dataset, FoodYum can now safely execute a distribution analysis to map out the pricing quartiles across Meat, Dairy, Produce, Bakery, and Snacks to ensure product accessibility for all customer income brackets.

---
## 💻 View the Code
You can view the full SQL data cleaning scripts in the repository here: 
[Click here to view the complete cleaning queries](notebook.ipynb)

---
## 📬 Let's Connect
**John Fafiolu O.** | **Data Analyst** 
I specialize in transforming raw, messy datasets into structured, strategic business solutions using SQL, Python, R, and Excel. 
*   **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/john-fafiolu-5475b3274/)
