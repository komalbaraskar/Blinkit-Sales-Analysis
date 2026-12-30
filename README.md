# BlinkIT Grocery Sales Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of BlinkIT grocery sales data using Python.

The main objective is to analyze sales performance, identify important business trends, understand customer purchasing patterns, and generate meaningful insights that can help improve business decisions.

The analysis covers product categories, outlet types, outlet locations, fat content, and other factors affecting sales.

## Project Details

| Category | Details |
|---|---|
| Project | BlinkIT Grocery Sales Analysis |
| Domain | Retail & Grocery Analytics |
| Programming Language | Python |
| Libraries | Pandas, NumPy, Matplotlib, Seaborn |
| Environment | Jupyter Notebook |
| Dataset | BlinkIT Grocery Sales Dataset |

## Dataset Information

The dataset contains information about grocery products and outlet sales.

- **Total Records:** 8,523
- **Total Columns:** 12
- **Product Categories:** 16
- **Outlet Identifiers:** 10

The original Excel dataset is included in the data/ folder of this repository.

## Project Objectives

1. Analyze overall grocery sales performance.
2. Understand sales distribution across product categories.
3. Compare sales across different outlet types and locations.
4. Identify and handle missing values and data quality issues.
5. Explore relationships between product features and sales.
6. Create meaningful visualizations.
7. Generate actionable business insights and recommendations.

## Tools and Technologies

- **Python:** Data analysis and processing.
- **Pandas:** Data manipulation and cleaning.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Jupyter Notebook:** Interactive analysis environment.

## Project Workflow

The project follows these steps:

1. Data Loading
2. Data Exploration
3. Data Cleaning
4. Missing Value Treatment
5. Duplicate Checking
6. Outlier Detection
7. Exploratory Data Analysis
8. Data Visualization
9. Business Insights
10. Recommendations

## Key Visualizations

### 1. Sales by Product Category

This visualization compares sales performance across different product categories.

![Sales by Category](visualizations/sales_by_category.png)

### 2. Sales by Outlet Type

This chart compares sales across different outlet types.

![Sales by Outlet Type](visualizations/sales_by_outlet_type.png)

### 3. Sales by Location

This visualization shows how sales vary across different outlet location tiers.

![Sales by Location](visualizations/sales_by_location.png)

### 4. Correlation Heatmap

The heatmap helps identify relationships between numerical variables in the dataset.

![Correlation Heatmap](visualizations/correlation_heatmap.png)

## Key Business Findings

Based on the analysis:

- Total recorded sales were approximately **1.20 million**.
- **Fruits and Vegetables** was the highest-selling product category.
- **Snack Foods** was the second-highest-selling category.
- **Supermarket Type 1** recorded the highest sales among outlet types.
- **Tier 3** locations recorded the highest sales among location tiers.

## Business Recommendations

Based on these findings, the following recommendations can be considered:

1. Focus on high-performing categories such as Fruits and Vegetables and Snack Foods.
2. Study the strategies of high-performing outlets to identify opportunities for other outlet types.
3. Evaluate product availability and inventory levels in high-demand categories.
4. Analyze location-wise sales trends to support better inventory and business planning.
5. Continue monitoring product and outlet performance to identify changing sales patterns.

## Project Structure

```text
Blinkit-Sales-Analysis/
│
├── data/
│   └── blinkit_cleaned.csv
│
├── notebooks/
│   └── Blinkit_Sales_Analysis.ipynb
│
├── reports/
│   ├── category_performance.csv
│   ├── outlet_performance.csv
│   └── product_contribution.csv
│
├── visualizations/
│   ├── sales_by_category.png
│   ├── sales_by_outlet_type.png
│   ├── sales_by_location.png
│   ├── correlation_heatmap.png
│   └── other analysis charts
│
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run This Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/komalbaraskar/Blinkit-Sales-Analysis.git
```

### Step 2: Open the Project Folder

```bash
cd Blinkit-Sales-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Set Up the Dataset

The original Excel dataset is not included in this repository.

To run the notebook from the beginning:

1. Obtain the BlinkIT Grocery Sales Excel dataset from an authorized source.
2. Place the file inside the `data/` folder.
3. Keep the filename as `BlinkIT Grocery Data.xlsx`.

Run all cells in sequence. Make sure the Excel dataset is available in the data/ folder with the filename BlinkIT Grocery Data.xlsx.


### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

```text
notebooks/Blinkit_Sales_Analysis.ipynb
```

Run the notebook cells in sequence.

## Conclusion

This project demonstrates how Python-based data analysis can be used to explore grocery sales data, identify business trends, and generate meaningful insights.

Through data cleaning, exploratory data analysis, and visualization, the project provides a better understanding of product and outlet sales performance.

**This project showcases practical skills in Python, Data Analysis, Data Cleaning, Exploratory Data Analysis (EDA), and Data Visualization.**

---