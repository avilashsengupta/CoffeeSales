# <span style="font-weight: bold">Coffee Sales Dashboard</span>



## Project Overview

This Power BI dashboard provides a comprehensive view of coffee sales performance. It tracks total sales, quantity sold, and trends across coffee types, time periods, weekdays, and hours. The dashboard is designed to help analyze sales patterns and optimize inventory or marketing strategies based on the data.



## Data Sources

- **Inferred Data Source**: The dataset is downloaded from Kaggle.

- **Dataset Link**: https://www.kaggle.com/datasets/navjotkaushal/coffee-sales-dataset

- **Key Entities**: Coffee types, sales amounts, quantities sold, dates, weekdays, and time of day (morning, afternoon, night).

- **Time Range**: Data spans from 1st March 2024 to 23rd March 2025.



## Data Model

- **Table**: Sales dataset from Kaggle with columns like Date, Time, Time_of_Day, coffee_name, money.

- **Filters**: Interactive filters for "Coffee Type", "Timeline" (containing Date Hierarchy) and "Weekday" (Monday to Sunday) allow dynamic data exploration.



## Report Structure

### Key Metrics

- **Total Sales**: 112.25K (currency not specified, likely USD or local currency).

- **Coffee Types**: 8 unique types.

- **Quantity Sold**: 3,547 units.



### Visuals

1. **Sales by Coffee Types**: Bar chart showing sales distribution across coffee types (e.g., Latte, Americano, Cappuccino).

2. **Sales by Time Series**: Line chart tracking sales trends from 1<sup>st</sup> March 2024 to 23<sup>rd</sup> March 2025.

3. **Weekly Sales**: Bar chart displaying Total Sales individually from Week 09 2024, to Week 12 2025.

4. **Quantity Sold by Hours**: Bar chart showing hourly sales distribution (6 AM to 10 PM).

5. **Coffee Types Sold**: Bar chart quantity sold for each coffee type.

6. **Sales by Weekday**: Bar chart comparing sales across weekdays (Monday to Sunday).

7. **Quantity by Day Time**: Pie chart breaking down quantity sold at different times of a day - morning, afternoon and night.

8. **Quantity Sold in Weekdays**: Table showing quantities sold by day (Monday to Sunday) across morning, afternoon, and night.



## DAX Measures and Calculations

- **Total Sales**: Aggregated sum of sales amounts.

- **Quantity Sold**: Sum of units sold.

- **Percentage Breakdown**: Calculated percentages for day time categories (morning, afternoon, night).

- **HourLabel**: Calculated HourLabel (6 AM to 10 PM) from Hour number 6 to 22.

- **WeekDisplay**: Extracted week numbers in the format WK WW, YYYY from YearWeek values calculated using Date column.
