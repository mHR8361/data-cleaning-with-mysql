# Data Cleaning with MySQL (Global Layoffs Dataset)

An end-to-end SQL data cleaning project using **MySQL** to prepare raw global layoffs data (`layoffs.csv`) for exploratory analysis and reporting.

## Cleaning Pipeline

The cleaning workflow is organized into three sequential SQL scripts:

1. **`remove_duplicate_row.sql`** — Creates a staging table and uses window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`) to identify and remove duplicate records safely without altering raw data.
2. **`standardize_data.sql`** — Trims whitespace, normalizes inconsistent industry and country labels, standardizes date formats (`STR_TO_DATE`), and converts columns to proper data types.
3. **`remove_useless_column.sql`** — Handles missing/null values, removes unrecoverable rows where both `total_laid_off` and `percentage_laid_off` are null, and drops temporary helper columns.

## Project Structure

```text
data-cleaning-with-mysql/
├── layoffs.csv                 # Raw global layoffs dataset
├── remove_duplicate_row.sql    # Step 1: Deduplication using window functions
├── standardize_data.sql        # Step 2: Text, category & date standardization
├── remove_useless_column.sql   # Step 3: Null handling & column cleanup
└── README.md
```

## Tools Used

- **MySQL** (CTEs, Window Functions, `STR_TO_DATE`, `TRIM`, self-joins, `ALTER TABLE`)

## How to Run

1. Import `layoffs.csv` into a MySQL database table.
2. Execute the scripts in order:
   1. `remove_duplicate_row.sql`
   2. `standardize_data.sql`
   3. `remove_useless_column.sql`
