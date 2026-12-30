# Diwali-Sale-Analysis-Python-Project
Exploratory Data Analysis on Diwali retail sales data using Python, Pandas, Matplotlib, and Seaborn to uncover customer demographics and top-performing product categories.
Diwali Sales Analysis (Exploratory Data Analysis)


Project Overview

This project performs an Exploratory Data Analysis (EDA) on a retail sales dataset (Diwali Sales Data.csv) containing 11,251 records across 15 columns. Using Python data analysis and visualization libraries, the notebook cleans the raw data and uncovers key customer demographics, regional trends, and high-performing product categories to help drive targeted marketing and inventory decisions.

Tech Stack & Libraries

• Python 3
• Pandas – Data loading, cleaning, manipulation, and aggregation
• NumPy – Numerical operations
• Matplotlib – Plot customization and layout formatting
• Seaborn – Statistical data visualization 

Data Cleaning & Preparation

Before analyzing the data, the following preprocessing steps were executed:
1. Handling Encoding: Loaded the CSV dataset using unicode_escape encoding to prevent character decoding errors.
2. Dropping Null Columns: Removed completely empty columns.
3. Removing Missing Values: Identified and dropped 12 rows containing null values in the Amount column, resulting in a clean dataset of 11,239 rows and 13 columns.
4. Data Type Conversion: Converted the Amount column from float64 to int64 for cleaner numerical reporting.
5. Column Renaming: Renamed the Zone column to Region for better readability.

Key Insights & Findings

• Gender & Purchasing Power: Female buyers account for the majority of orders and generate more than double the total sales revenue compared to male buyers.
• Age Group: The 26–35 years age bracket represents the largest customer segment in both order volume and total spending, followed by the 36–45 and 18–25 age groups.
• Top Performing States: Uttar Pradesh, Maharashtra, and Karnataka lead in both total number of orders and overall sales revenue.
• Marital Status: Unmarried/single buyers (0) placed slightly more orders and contributed higher overall sales than married buyers.
• Top Occupations: Customers working in the IT Sector, Healthcare, and Aviation industries contribute the highest volume of purchases.
• Product Categories & IDs: Food, Clothing & Apparel, and Electronics & Gadgets are the top revenue-generating categories. The highest-ordered individual products include P00265242, P00110942, and P00237542.

Target Customer Summary

Based on the analysis, the primary target audience for festive campaigns consists of women aged 26–35 years residing in Uttar Pradesh, Maharashtra, and Karnataka, working in IT, Healthcare, or Aviation, with a strong preference for Food, Clothing, and Electronics.

How to Run

1. Clone or download the repository containing the .ipynb notebook and Diwali Sales Data.csv.
2. Update the file path in pd.read_csv() to match the local directory of your CSV file.
3. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code and run all cells sequentially.
