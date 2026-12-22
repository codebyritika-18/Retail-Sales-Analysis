# Retail Sales & Customer Insights Analysis

## Project Overview

This project focuses on analyzing retail sales data to understand business performance, customer purchasing behavior, product performance, and sales trends.

Using Python and its data analysis libraries, the project explores sales, profit, quantity, customer activity, regional performance, and shipping patterns to identify meaningful business insights and support data-driven decision-making.

## Project Objectives

- Analyze overall sales and business profitability.
- Identify top-performing product categories and sub-categories.
- Understand regional and state-wise sales performance.
- Analyze customer purchasing behavior.
- Identify top-selling and least profitable products.
- Explore monthly and yearly sales trends.
- Understand the relationship between discounts and profitability.
- Analyze shipping performance.

## Dataset

**Dataset:** Sample Superstore Dataset

**Source:** [Kaggle – Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

The dataset contains retail transaction information, including:

- Order ID and Order Date
- Customer ID and Customer Name
- Product Category and Sub-Category
- Sales, Quantity, Discount and Profit
- Region, State and City
- Ship Mode and Ship Date

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis |

## Project Workflow

### 1. Data Collection
- Downloaded the Sample Superstore dataset from Kaggle.
- Loaded the CSV file into Python using Pandas.

### 2. Data Cleaning and Preprocessing
- Inspected dataset structure and data types.
- Checked missing values and duplicate records.
- Converted date columns into datetime format.
- Created additional features such as Order Year, Order Month and Shipping Days.
- Performed data validation and numerical analysis.

### 3. Exploratory Data Analysis (EDA)

The following analyses were performed:

- Overall Business Performance
- Category-wise Sales and Profit Analysis
- Sub-category Performance Analysis
- Region-wise and State-wise Analysis
- Customer Analysis
- Product Performance Analysis
- Monthly and Yearly Sales Trends
- Discount vs. Profitability Analysis
- Shipping Performance Analysis

## Key Business Metrics

The initial analysis produced the following results:

| Metric | Value |
|---|---:|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Total Quantity Sold | 37,873 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Overall Profit Margin | 12.47% |

## Initial Business Insights

- Technology generated the highest sales and profit among the three product categories.
- Office Supplies recorded the highest quantity sold.
- Furniture generated comparatively lower profit despite substantial sales.
- The analysis highlights the importance of evaluating profitability alongside revenue.

## Project Structure

```text
Retail-Sales-Analysis/
│
├── ProjectDataset/
│   ├── SampleSuperstore.csv
│   └── Superstore_Cleaned.csv
│
├── Python/
│   └── retailsaleAnalysis.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/codebyritika-18/Retail-Sales-Analysis.git
```

2. Navigate to the project directory:

```bash
cd Retail-Sales-Analysis
```

3. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook inside the `Python` folder and run the cells.

## Future Improvements

- Perform advanced business analysis using SQL.
- Build an interactive Tableau dashboard.
- Add more customer segmentation analysis.
- Develop additional visualizations and business recommendations.

## Author

**Ritika Maske**






