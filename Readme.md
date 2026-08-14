# E-Commerce Sales Analytics

An end-to-end **E-Commerce Sales Analytics** project using Python, Pandas, NumPy, Matplotlib, and Seaborn. The project analyzes transactional retail data to identify sales trends, top-performing products, country-wise performance, and relationships between product quantity and revenue.

## Project Overview

The goal of this project is to transform raw e-commerce transaction data into meaningful business insights using **Python-based data analysis and visualization**.

The analysis covers:

* Data cleaning and preprocessing
* Revenue calculation
* Overall business metrics
* Product performance analysis
* Monthly revenue trends
* Country-wise revenue analysis
* Quantity vs. revenue analysis
* Data visualization

## Dataset

The project uses the **Online Retail Dataset**, which contains transactional data from an online retail store.

Important columns include:

| Column        | Description                  |
| ------------- | ---------------------------- |
| `InvoiceNo`   | Transaction/invoice number   |
| `StockCode`   | Product identifier           |
| `Description` | Product description          |
| `Quantity`    | Number of items purchased    |
| `InvoiceDate` | Date and time of transaction |
| `UnitPrice`   | Price per item               |
| `CustomerID`  | Customer identifier          |
| `Country`     | Customer's country           |

A new column was created during preprocessing:

```text
Revenue = Quantity × UnitPrice
```

## Tech Stack

* **Python**
* **Pandas** — Data manipulation and analysis
* **NumPy** — Numerical operations
* **Matplotlib** — Data visualization
* **Seaborn** — Statistical visualization
* **Jupyter Notebook / VS Code**

## Project Workflow

```text
Raw Dataset
     ↓
Data Inspection
     ↓
Data Cleaning
     ↓
Feature Creation
     ↓
Exploratory Data Analysis
     ↓
Business Analysis
     ↓
Data Visualization
     ↓
Business Insights
```

## Data Cleaning

The following preprocessing steps were performed:

* Converted `InvoiceDate` into a datetime format
* Created the `Revenue` column
* Removed transactions with invalid quantities
* Removed transactions with invalid prices
* Checked for duplicate records
* Investigated missing values
* Kept missing `CustomerID` values for overall sales analysis
* Used only records with valid `CustomerID` when customer-level analysis is required

## Key Business Metrics

The cleaned dataset contains approximately:

* **Total Revenue:** £10.64M
* **Transactions:** 19,960
* **Products:** 3,922
* **Customers:** 4,338
* **Countries:** 38

## Analysis Performed

### 1. Product Performance Analysis

Products were grouped by `StockCode` to calculate total revenue and quantity sold.

This helps identify:

* Highest-revenue products
* Most frequently sold products
* High-volume products
* Products with high revenue but relatively low quantity

### 2. Monthly Revenue Analysis

Transaction dates were used to calculate monthly revenue.

This helps identify:

* Revenue trends over time
* Highest-performing months
* Lowest-performing months
* Seasonal patterns

### 3. Country-wise Sales Analysis

Revenue was grouped by country to identify the strongest markets.

This helps answer:

* Which countries generate the most revenue?
* Which markets contribute most to overall sales?
* How geographically distributed are sales?

### 4. Quantity vs Revenue Analysis

A scatter plot was used to study the relationship between:

```text
Quantity Sold
       vs
Revenue
```

A logarithmic scale can be used to better visualize the highly skewed revenue distribution.

## Visualizations

The project includes visualizations such as:

* Monthly Revenue Trend
* Top Products by Revenue
* Top Products by Quantity Sold
* Top Countries by Revenue
* Quantity Sold vs Revenue
* Revenue Distribution Analysis

Example:

```python
sns.scatterplot(
    data=filtered_products,
    x="Quantity",
    y="Revenue"
)

plt.yscale("log")
plt.title("Quantity Sold vs Revenue")
plt.xlabel("Quantity Sold")
plt.ylabel("Revenue (log scale)")

plt.tight_layout()
plt.show()
```

## Key Insights

The analysis can be used to identify:

* Products responsible for a large share of revenue
* Products with high sales volume but relatively low revenue
* Revenue fluctuations across different months
* Countries that contribute significantly to sales
* Outliers in product sales
* The relationship between sales volume and revenue

## Project Structure

```text
ecommerce-sales-analytics/
│
├── data/
│   └── online_retail.csv
│
├── notebooks/
│   └── ecommerce_analysis.ipynb
│
├── sql/
│   └── analysis.sql
│
├── README.md
│
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd ecommerce-sales-analytics
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Or install them manually:

```bash
pip install pandas numpy matplotlib seaborn
```

## Running the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
notebooks/ecommerce_analysis.ipynb
```

Run the cells sequentially to reproduce the analysis.

## Future Improvements

Possible extensions include:

* SQL-based analysis of the cleaned dataset
* Customer segmentation using RFM analysis
* Repeat-purchase analysis
* Product category analysis
* Sales forecasting
* Interactive dashboards
* Automated reporting

## Skills Demonstrated

This project demonstrates practical knowledge of:

* Python
* Pandas
* NumPy
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Aggregation
* `groupby()`
* `merge()`
* Data Filtering
* Feature Engineering
* Statistical Visualization
* Matplotlib
* Seaborn
* Business-oriented Data Analysis

## Author

**Vivek Verma**

ECE Student | Data Analytics & Software Development

---

If you found this project useful, consider giving the repository a ⭐.
