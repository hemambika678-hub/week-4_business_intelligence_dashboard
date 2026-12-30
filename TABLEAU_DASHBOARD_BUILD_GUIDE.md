# Tableau Public Dashboard — Mobile Submission Guide

## Important
This project includes a cleaned business dataset, prepared analysis outputs, dashboard design instructions and an interactive HTML preview. The HTML preview is **not** a Tableau workbook and is not a substitute for publishing a Tableau Public visualization. Tableau Public authoring and publishing must be completed in Tableau's web interface or Tableau Public app, and the final public visualization URL must be copied into your internship dashboard.

## Dataset
- `data/business_sales_dataset_clean.csv` — cleaned dataset to upload to Tableau
- `data/business_sales_dataset.csv` — original dataset with one blank city and one duplicate row to demonstrate cleaning
- `data/data_dictionary.csv` — column descriptions

The dataset is synthetic and contains 180 unique orders across four regions, three product categories and 30 fictional customers.

## Dashboard design
Create one dashboard named **Business Performance Overview** with:
1. KPI cards: Total Sales, Total Profit, Orders, Units Sold, Average Order Value, Profit Margin.
2. Sales by Region — horizontal or vertical bar chart.
3. Sales by Category — bar chart.
4. Monthly Sales Trend — line chart.
5. Top 10 Customers by Sales — sorted bar chart or table.
6. Filters: Region, Category, Order Date, Customer. Apply filters to all relevant worksheets.

## Suggested Tableau calculations
- Total Sales: `SUM([Sales_INR])`
- Total Profit: `SUM([Profit_INR])`
- Orders: `COUNTD([Order_ID])`
- Units Sold: `SUM([Quantity])`
- Average Order Value: `SUM([Sales_INR]) / COUNTD([Order_ID])`
- Profit Margin: `SUM([Profit_INR]) / SUM([Sales_INR])`

Format Sales and Profit as Indian Rupees and Profit Margin as a percentage.

## How to attempt on Android
1. Download and extract this ZIP using your phone's Files app.
2. Open Chrome and visit https://public.tableau.com/ and sign in or create a Tableau Public account.
3. If the mobile site does not show authoring controls, open Chrome menu (⋮) and enable **Desktop site**. Rotate the phone to landscape.
4. If Tableau Public web authoring is available, create a workbook and upload `business_sales_dataset_clean.csv` as the data source.
5. Build the worksheets and dashboard using the design above. Save/publish to Tableau Public.
6. Copy the published visualization URL.
7. Upload the dataset, this README, SQL-like documentation and preview file to a GitHub repository.
8. Publish the LinkedIn post and submit the GitHub repository URL plus the actual Tableau Public visualization URL if Codomax accepts it. If its deliverable field only asks for GitHub and LinkedIn, submit those two links and include the Tableau URL in your GitHub README.

## If Tableau authoring is unavailable on your phone
Do not claim that the Tableau dashboard is published. Keep this project ZIP as your prepared work, upload it to GitHub, and ask the internship coordinator whether a mobile-created dashboard preview is acceptable or whether they can allow a later Tableau Public publish. Tableau Public desktop authoring may be required for full completion.
