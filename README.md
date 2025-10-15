# OIBSIP_dataanalytics_01

# 📊 Task 1: Retail Sales Data Exploratory Analysis (EDA)

## **Internship**
**Oasis Infobyte** - Data Analytics Internship (Virtual)

## **Project Goal**
The primary objective of this project was to perform a comprehensive Exploratory Data Analysis (EDA) on a retail sales dataset. The aim was to clean the data, uncover underlying trends in sales and customer behavior, and generate actionable business insights and recommendations.

## **Dataset**
The project utilized the `retail_sales_dataset.csv` (simulated) dataset, which contains transactional records including Customer IDs, Sales figures, Product Categories, and Order Dates.

## **Key Steps & Methodology**

1.  **Data Cleaning:** Handled missing values (dropped NaN rows) and ensured the `OrderDate` column was correctly converted to datetime format.
2.  **Descriptive Statistics:** Calculated mean, median, mode, and standard deviation for key numerical features like `Sales` and `Total Amount`.
3.  **Feature Relationships:** Explored correlations between numeric features using a **Seaborn Heatmap**.
4.  **Time Series Analysis:** Aggregated data to analyze **Monthly Sales Trends** over time.
5.  **Customer Profiling:** Identified the **Top 10 Customers by Total Spending** and analyzed **Sales Distribution by Age Group** (using a pie chart) and **Gender**.
6.  **Product Analysis:** Visualized the **Top 10 Product Categories by Total Sales**.

## **Tools and Libraries**
* **Python**
* **Pandas:** Data manipulation.
* **NumPy:** Numerical operations.
* **Matplotlib & Seaborn:** Visualization (Histograms, Violin Plots, Bar Charts, Heatmaps, Scatter Plots).

## **Actionable Conclusions & Recommendations**
* **Customer Loyalty:** Focus marketing efforts and loyalty programs on the top 10 spending customers.
* **Inventory Optimization:** Optimize stock levels based on the performance of the top-selling product categories.
* **Marketing Strategy:** Use insights from the Age Group and Gender sales analysis for targeted advertising campaigns.

## **File Structure**
* `exploratory_data_analysis_(eda)_on_retail_sales_data.py` - Primary Python script containing the entire analysis and visualizations.
* `retail_sales_dataset.csv` - The original dataset file.
* `README.md` - This documentation file.
