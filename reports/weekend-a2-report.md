# Assignment 2: Data Wrangling and Exploratory Analysis

## Question Explored

In this analysis, I explored customer spending and tipping behavior using the Seaborn Tips dataset. I focused on the relationship between the total bill and tip amount and how average spending differs across days of the week and meal times.

## Data Cleaning

I checked the dataset for missing values, incorrect data types, and duplicate rows. Missing numeric values were handled using the median, while missing categorical values were handled using the most frequent category. Duplicate rows were removed to avoid affecting the analysis.

## Feature Engineering

I used Pandas `groupby()` to calculate the average total bill and average tip for each day. These statistics were then merged back into the main dataframe. I also created a pivot table to compare average bills between lunch and dinner across different days.

## NumPy Computation

I converted the `total_bill` column into a NumPy array and used vectorized operations to standardize the values. The standardized values were added to the dataframe as a new column called `bill_standardized`.

## Findings

The analysis shows that customers who have higher total bills generally give higher tips. This relationship is shown in **Figure 1: Higher Total Bills Generally Have Higher Tips**.

The analysis also shows that average total bills differ across the days of the week. This is shown in **Figure 2: Average Restaurant Bills Differ Across Days**.

The GroupBy analysis helped compare average bills and tips for each day, while the pivot table provided a comparison between lunch and dinner.

## Limitation

One limitation of this analysis is that the dataset is relatively small and represents a specific restaurant tipping dataset. Therefore, the findings may not represent spending and tipping behavior in all restaurants or populations.

## Conclusion

This assignment helped me practice data cleaning, Pandas GroupBy, merging, pivot tables, NumPy vectorized calculations, and Matplotlib visualization. The analysis provided a simple way to understand spending and tipping patterns in the dataset.
