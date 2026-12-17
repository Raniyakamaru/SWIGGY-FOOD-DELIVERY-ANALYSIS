# SWIGGY-FOOD-DELIVERY-ANALYSIS
Student Name: Raniya Kamaru | Tools used: Jupyter Notebook, Python, Pandas, NumPy, Matplotlib, Seaborn

## 1. Project overview
This project focuses on analyzing Swiggy food delivery data using Python to understand business performance, customer behavior, restaurant performance, revenue trends, and delivery efficiency.

The project uses data analysis and visualization techniques to transform raw food delivery data into meaningful business insights. A consolidated analytics dashboard was developed using Python, Pandas, Matplotlib, and Seaborn in Jupyter Notebook.

## 2. Dataset
The project uses a Swiggy Food Delivery dataset containing 15,000 records and 15 columns.
- Total Orders: 15000
- Delivered Orders
- Cancelled Orders
- Returned Orders
- Total Revenue: 9,178,830
- average order value 611.92

## 3. Data preparation
The following data preparation steps were performed:
1. Loaded the dataset using Pandas.
2. Inspected the dataset structure, dimensions, and data types.
3. Checked for missing values and duplicate records.
4. Converted numerical columns into appropriate numeric formats.
5. Converted order dates into date-time format.
6. Extracted additional time-based features:Year, Month, Month Name, Day Name, Order Hour, Time Period
7. Prepared the cleaned dataset for further analysis.

## 4. KPI definitions
KPI: Definition
- Total Orders: Total number of orders in the dataset: 15000
- delivered orders: 14,083
- Total Revenue: Sum of order values
- Average Rating: Mean customer rating: 3.99

## 5. Dashboard preview
<img width="5890" height="7388" alt="SWIGGY DASHBOARD" src="https://github.com/user-attachments/assets/3b0f333b-7f3b-4225-909b-c23cd918f7e8" />

## 6. Key findings
The analysis is designed to identify:
- The most popular food categories based on order volume.
- Restaurants receiving the highest number of orders.
- Differences in revenue performance across cities.
- Customer satisfaction patterns through ratings.
- Variations in delivery time across locations.
- Monthly, daily, and hourly ordering patterns.
- Relationships between order value, delivery time, and customer ratings.

## 7. Recommendations
Based on the analytical framework, the following recommendations can help improve business performance:
1. Improve Delivery Efficiency: Monitor cities and areas with higher delivery times and optimize delivery operations.
2. Focus on High-Performing Restaurants: Build stronger partnerships with restaurants generating higher order volumes.
3. Promote Popular Food Categories: Use customer ordering preferences to design targeted promotions and offers.
4. Improve Customer Satisfaction: Monitor customer ratings and investigate factors contributing to lower ratings.
5. Reduce Order Cancellations: Identify potential reasons for cancellations and improve order fulfillment processes.
6. Optimize Marketing Strategies: Use daily, hourly, and monthly order trends to plan promotional campaigns.
7. Increase Revenue: Explore opportunities to improve average order value through relevant offers and restaurant partnerships.

## 8. How to use the dashboard
The final dashboard is available as a consolidated visualization containing KPI cards, charts, and business insights.
- Step 1: Download the Project: Clone or download this GitHub repository.
- Step 2: Install Required Libraries. Run the following command:pip install pandas numpy matplotlib seaborn jupyter
- Step 3: Open Jupyter Notebook- Start Jupyter Notebook:jupyter notebook
- Step 4: Open the Project Notebook. Open: Swiggy_Food_Delivery_Analytics.ipynb
- Step 5: Load the Dataset: Place the dataset in the appropriate working directory and update the file path in the notebook if required.
- Step 6: Execute the Notebook: Run the notebook cells sequentially to perform data preparation, analysis, visualization, and dashboard generation.
- Step 7: View the Final Dashboard: The notebook generates a consolidated Swiggy analytics dashboard that can also be saved as a high-resolution PNG image.

## 9. Limitations
- The analysis depends on the quality and completeness of the available dataset.
- The findings represent the records included in the dataset and may not reflect the entire Swiggy business.
- The dataset may not contain all operational factors affecting delivery performance.
- Customer behavior and preferences may change over time.
- Correlation between variables does not necessarily imply causation.
- The dashboard is a static analytical dashboard developed in Jupyter Notebook; it does not provide live or real-time order tracking.
- Business recommendations should be validated using additional operational data before implementation.
