
# E-commerce Data Analysis Project

## Overview
This project analyzes e-commerce order data to identify key sales trends and performance metrics.

## Tools Used
* Python
* Pandas
* Jupyter Notebook

## Key Files
* `ecommerce_data_analysis.ipynb`: The main analysis notebook.
* `cleaned_orders.csv`: The processed dataset.
## Task 2: Database Setup & SQL Analytics

### Overview
In this task, a SQLite database was established to manage e-commerce data and execute data analytics queries using Python and SQL.

### Files Included
- **`db_utils.py`**: Python module containing helper functions to establish database connections and execute queries safely.
- **`queries.sql`**: SQL scripts for analyzing sales, customer behaviors, and product performance.
- **`task2_setup.py`**: Script to initialize the SQLite database schema and populate it with initial sample data.
- **`ecommerce.db`**: SQLite database file storing relational e-commerce tables.

### Key Queries & Analysis Handled
1. **Total Revenue & Sales**: Calculated aggregate sales figures and order volume.
2. **Customer Insights**: Identified top-spending customers and order frequencies.
3. **Product Performance**: Analyzed top-selling product categories and stock levels.

### How to Run
1. Run `task2_setup.py` to create and populate the database:
   ```bash
   python task2_setup.py
