# DATA ANALYSIS PROJECT
## Customer Orders Analysis and Statistical Hypothesis Testing

---

## 1. Project Overview

This project contains two Python data analysis case studies:

1. **Customer Orders Analysis** – a retail / e-commerce dataset of about **40,000 orders** (2020–2024). The analysis answers 25 business questions on customers, sales, profit, discounts, categories and repeat buyers, and covers the full workflow from data collection and cleaning to EDA and a sales & profit dashboard.
2. **Hypothesis Testing** – a financial dataset (stock price, interest rate, inflation, GDP growth, bond yield) used to apply statistical tests and turn the results into business insights.

The analysis is done in **Jupyter Notebooks** using Pandas, NumPy, Matplotlib, Seaborn and SciPy.

> The repository is named *PowerBi-project*, but the current analysis is done in Python. The Power BI report file is not included in this repository.

---

## 2. Project Features

### A. Customer Orders Analysis (`data analysis.ipynb`)

- Data Collection Questions (source, structure, keys, time range)
- Data Cleaning (missing values, duplicates, data types)
- Merging Orders with Customer Name Data
- EDA and Summary Statistics
- 25 Business Questions, including:
  - Unique customers and top countries
  - Total sales, total profit and average discount
  - Best and worst categories / sub-categories
  - Discount vs profit correlation
  - Profit margin per category
  - Repeat customers and high-value customers
- Sales & Profit Dashboard (6 charts)
- Correlation Heatmap

### B. Hypothesis Testing (`Hypothesis_testing.ipynb`)

- Data Loading and Cleaning
- Univariate Analysis (distributions)
- Bivariate Analysis and Correlation Matrix
- Outlier Detection (box plots)
- One-Sample T-Test
- Two-Sample T-Test (A/B Test)
- Pearson Correlation Test
- Shapiro-Wilk Normality Test
- Business Insights and Recommendations

---

## 3. Technology Stack

### Language

- Python 3

### Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

### Tools

- Jupyter Notebook
- Microsoft Excel (source data)
- Git
- GitHub

---

## 4. Project Architecture

```text
   Customer_Orders_Dataset.xlsx    Customer name data.xlsx
                 |                           |
                 +-------------+-------------+
                               |
                               v
                     data analysis.ipynb
                               |
     +-----------+-------------+-------------+-----------+
     |           |             |             |           |
     v           v             v             v           v
   Data        Data          EDA &        25 Business  Sales &
 Collection   Cleaning     Statistics     Questions    Profit
                                                       Dashboard

        Financial Dataset (Stock, Interest, Inflation, GDP)
                               |
                               v
                   Hypothesis_testing.ipynb
                               |
     +-----------+-------------+-------------+-----------+
     |           |             |             |           |
     v           v             v             v           v
  Cleaning   Univariate    Bivariate      Outlier    Hypothesis
             Analysis      Analysis      Detection     Tests
```

---

## 5. Complete Project Structure

```text
PowerBi-project/
│
├── cov_matrix Vs corr_matrix.csv
├── Customer name data.xlsx
├── Customer_Orders_Dataset.xlsx
├── data analysis.ipynb
├── heights_with_outliers (1).csv
├── heights_with_outliers.csv
├── Hypothesis_testing.ipynb
├── income_savings_debt.csv
├── Project.rar
├── README.md
├── right_skewed_data.csv
├── share_price.csv
├── Titanic Data.xlsx
└── screenshots/
    ├── 01_sales_profit_dashboard.png
    ├── 02_sales_correlation.png
    ├── 03_stock_feature_distribution.png
    ├── 04_stock_correlation_matrix.png
    ├── 05_interest_inflation_scatter.png
    └── 06_outlier_boxplots.png
```

---

## 6. Dataset Description

### Customer Orders Dataset

| Property | Value |
|---|---:|
| Orders | 39,995 |
| Columns | 19 (20 after merge) |
| Time range | 2020-01-01 to 2024-12-31 |
| Primary key | `OrderID` |
| Foreign key | `CustomerID` |
| Missing values | None |
| Duplicate rows | 0 |

Main columns: Order Date, Segment, Country, City, State, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit.

### Financial Dataset

50 records with Stock Price, Bond Yield, GDP Growth, Inflation Rate and Interest Rate.

### Practice Datasets

The repository also includes small practice datasets (Titanic, heights with outliers, income-savings-debt, right-skewed data, share price) used for statistics exercises.

---

## 7. Prerequisites

- Python 3.9 or higher
- Jupyter Notebook

```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl jupyter
```

---

## 8. Setup and Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/twaske2-dotcom/PowerBi-project.git
cd PowerBi-project
```

### Step 2: Start Jupyter

```bash
jupyter notebook
```

### Step 3: Open a Notebook

- `data analysis.ipynb` – Customer Orders Analysis
- `Hypothesis_testing.ipynb` – Hypothesis Testing

Run all cells from top to bottom.

---

## 9. Key Results

### Customer Orders

| Result | Value |
|---|---:|
| Average sales per order | 229.76 |
| Average profit per order | 28.65 |
| Average discount | 16% |
| Discount vs profit correlation | −0.22 |
| Repeat customers (more than 1 order) | 9,083 |

| Category | Avg Profit Margin |
|---|---:|
| Technology | 15.6% |
| Office Supplies | 13.8% |
| Furniture | 3.9% |

**Insight:** Higher discounts reduce profit, and Furniture earns a much lower margin than the other categories.

### Hypothesis Tests

| Test | Result |
|---|---|
| One-sample t-test (mean stock price = 500) | p < 0.001 → Reject H0 |
| A/B test: stock price in high vs low interest periods | p < 0.001 → Significant difference |
| Pearson: inflation vs stock price | r = 0.02, p = 0.89 → No significant correlation |
| Shapiro-Wilk normality | Stock price, bond yield and interest rate normal; GDP growth and inflation not normal |

---

## 10. Output Screenshots

### Sales & Profit Dashboard

![Sales and Profit Dashboard](screenshots/01_sales_profit_dashboard.png)

### Sales Correlation

![Sales Correlation](screenshots/02_sales_correlation.png)

### Financial Feature Distributions

![Feature Distributions](screenshots/03_stock_feature_distribution.png)

### Financial Correlation Matrix

![Correlation Matrix](screenshots/04_stock_correlation_matrix.png)

### Interest Rate and Inflation vs Stock Price

![Scatter Plots](screenshots/05_interest_inflation_scatter.png)

### Outlier Detection

![Box Plots](screenshots/06_outlier_boxplots.png)

---

## 11. Future Enhancements

- Add the Power BI (`.pbix`) dashboard for the Customer Orders data
- Add SQL queries for the business questions
- Customer segmentation (RFM analysis)
- Sales forecasting
- Larger financial dataset for stronger statistical tests

---

## 12. Conclusion

This project shows a complete data analysis workflow: understanding the data, cleaning it, answering real business questions with Pandas, visualizing sales and profit, and applying statistical hypothesis tests to support decisions with evidence.

---

## Author

**Tejas Sunil Waske** – MCA, Jain University, Bangalore

---

**END OF README**
