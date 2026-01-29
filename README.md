# Top 10 Economies by GDP in 2023 (IMF)

## Project Overview
This project uses Python to extract nominal GDP data from Wikipedia through web scraping.  
The dataset is cleaned, transformed from Million USD to Billion USD, and analyzed to identify the top 10 largest economies in the world based on IMF estimates for 2023.

A bar chart visualization is created to clearly compare GDP values across countries in descending order, from highest to lowest.

## Problem Statement
Economic data is often published in complex tables that are not immediately ready for analysis.  
The goal of this project is to programmatically extract raw GDP data, clean and standardize it, and present it in a clear and interpretable format that highlights the world’s largest economies.

## Data Source
Wikipedia — IMF nominal GDP estimates  
Accessed via the Internet Archive to ensure data stability and reproducibility.

## Tools & Libraries Used
- Python
- pandas
- numpy
- requests
- matplotlib
- Jupyter Notebook

## Methodology
1. Sent an HTTP request to a Wikipedia page containing GDP data.
2. Extracted HTML tables using pandas.
3. Identified and selected the IMF GDP table.
4. Cleaned and reshaped the data:
   - Removed non-country rows
   - Selected relevant GDP columns
   - Converted GDP values from Million USD to Billion USD
   - Rounded values for readability
5. Sorted countries by GDP in descending order.
6. Created and labeled a bar chart visualization.
7. Exported the cleaned dataset to a CSV file.

## Visualization
The chart below shows the Top 10 Economies by GDP (IMF, 2023):

![Top 10 Economies by GDP](top_10_gdp_bar_chart.png)

## Project Files
- `top_10_gdp_web_scraping.ipynb` — Jupyter Notebook containing the full analysis
- `Largest_economies.csv` — Cleaned GDP dataset
- `top_10_gdp_bar_chart.png` — Visualization image
- `README.md` — Project documentation

## Key Takeaways
- The United States and China dominate global GDP by a significant margin.
- GDP values drop sharply after the top two economies.
- Web scraping enables automated access to real-world economic data for analysis and visualization.

## Author
Nancy Kiplimo  
Business, Data, and Research Analyst