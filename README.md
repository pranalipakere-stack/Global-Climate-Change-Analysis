# Global Climate Change Analysis 🌍

## Project Overview
This project explores historical global land temperature data using Python. The goal is to understand temperature patterns and trends across different years, decades, months, and countries.

## Dataset
- **Dataset:** Berkeley Earth – Climate Change: Earth Surface Temperature Data
- **File:** `GlobalLandTemperaturesByCountry.csv`
- **Source:** [Kaggle – Climate Change: Earth Surface Temperature Data](https://www.kaggle.com/datasets/berkeleyearth/climate-change-earth-surface-temperature-data)
- **Original records:** 577,462
- **Columns:** Date, Average Temperature, Average Temperature Uncertainty, Country

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Data Cleaning
- Checked dataset structure and data types.
- Identified missing values and duplicate records.
- Converted the date column into datetime format.
- Removed Antarctica because its temperature values were missing.
- Removed records with missing average temperature.
- Extracted Year and Month from the date column.
- Created a cleaned dataset for analysis.

## Exploratory Data Analysis
The project includes:

1. Distribution of average temperatures.
2. Yearly average temperature trends.
3. Top 10 hottest and coldest countries/regions.
4. Monthly average temperature analysis.
5. Temperature uncertainty analysis.
6. Country comparison: India, China, and the United States.
7. Yearly data coverage analysis.
8. Decade-wise temperature trends.
9. Temperature changes between decades.
10. India’s decade-wise temperature analysis.

## Key Findings
- The overall average temperature across available records was approximately **17.19°C**.
- Djibouti had the highest average temperature among the country and region entries, approximately **28.82°C**.
- Greenland had the lowest average temperature, approximately **-18.59°C**.
- July had the highest monthly average temperature, approximately **22.21°C**.
- January had the lowest monthly average temperature, approximately **11.64°C**.
- The decade-wise analysis showed an overall upward pattern in average temperatures.
- India's decade-wise analysis also showed an overall upward pattern.

## Limitations
- The dataset ends in September 2013.
- The final year and decade are incomplete.
- The analysis uses simple averages and does not apply geographic area weighting.
- The dataset includes territories and regional entries in addition to independent countries.
- Historical data coverage varies across years.

These findings are descriptive and should not be interpreted as official global temperature change estimates.

## Conclusion
This project helped me explore historical land temperature patterns using Python. Through data cleaning, exploratory data analysis, trend analysis, country comparisons, and data visualization, I gained practical experience working with real-world datasets using Pandas and Matplotlib.

## Project File
- `Global.ipynb` – Jupyter Notebook containing the complete analysis.
