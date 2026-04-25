# Experiment-20
# Aim
To perform COVID-19 data analysis using Pandas and visualize insights from real-world dataset.
# Theory
1. Pandas: A Python library used for data manipulation and analysis using DataFrames.
2. read_csv(): Used to load dataset from a CSV file into a DataFrame.
3. head(): Displays the first few rows of the dataset for quick preview.
4. drop(): Removes unwanted columns or rows from the dataset.
5. axis: Defines whether operation is applied on rows (0) or columns (1).
6. info(): Provides summary of dataset including data types, non-null values, and memory usage.
7. astype(): Used to convert data type of a column (e.g., string to datetime or integer).
8. datetime64: A data type used for storing date and time values in proper format.
9. Feature Engineering: Creating new columns from existing data to derive insights.
10. Active Cases: Calculated as Confirmed − Recovered − Deaths to find current cases.
11. max(): Returns maximum value from a column (used to find latest date).
12. Filtering: Selecting rows based on conditions using boolean indexing.
13. groupby(): Groups data based on a column and performs aggregation.
14. Aggregation: Applying functions like sum(), mean() on grouped data.
15. sum(): Calculates total values for grouped data.
16. reset_index(): Converts grouped index into a normal column.
17. nunique(): Returns number of unique values in a column.
18. unique(): Returns unique elements present in a column.
19. iloc: Used for integer-based indexing to access specific rows.
20. Sorting: Arranging data in ascending or descending order using sort_values().
21. sort_values(): Sorts dataset based on column values.
22. Boolean Indexing: Used to filter data using conditions (e.g., country == India).
23. fillna(): Replaces missing values with specified value.
24. Choropleth Map: A map visualization where regions are colored based on data values.
25. px.choropleth(): Used to create world map visualization using Plotly.
26. locationmode: Defines how location data is interpreted (e.g., country names).
27. color_continuous_scale: Defines color gradient used in map visualization.
28. range_color: Sets range for color scaling.
29. Time Series Analysis: Analysis of data over time using date column.
30. Date-wise Grouping: Grouping data by date to analyze trends over time.
31. Top N Analysis: Selecting top records (e.g., top 20 countries) based on values.
32. Data Cleaning: Handling missing or inconsistent data for accurate analysis.
# Conclusion
This experiment helped in analyzing real-world COVID-19 data using Pandas. It improved understanding of data cleaning, grouping, filtering, and visualization techniques. It also demonstrated how to extract meaningful insights such as active cases, country-wise analysis, and time-based trends.
