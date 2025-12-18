# Retail Transaction Analysis & Customer Segmentation

## Project Overview
This project analyzes retail transaction data to identify purchasing behaviors and optimize sales strategies for a chips category. The analysis covers data cleaning, exploratory data analysis (EDA), and statistical hypothesis testing.

**Key Goals:**
* Clean raw transaction data and handle outliers.
* Identify sales trends and seasonality (e.g., impact of holidays).
* Define customer segments willing to pay a premium price.

## Tech Stack
* **Python**: Pandas, NumPy (Data Manipulation)
* **Visualization**: Matplotlib, Seaborn
* **Statistics**: Scipy (t-test)

## Key Insights
1. **Seasonality:** Identified a significant drop in sales during late December (Christmas store closures).
2. **Product Analysis:** Filtered out non-chip items (salsas) to ensure metric accuracy. The most popular pack size is 175g.
3. **Customer Segments:**
   * **"Mainstream - Young Singles/Couples"** are the most valuable segment.
   * Hypothesis testing (t-test) confirmed with **97% confidence (p-value = 0.03)** that this segment pays a significantly higher price per unit than others.

## How to Run
1. Clone the repository.
2. Install dependencies: `pip install pandas matplotlib seaborn scipy`.
3. Open `Retail_Transactions_Analysis.ipynb` in Jupyter Notebook.
