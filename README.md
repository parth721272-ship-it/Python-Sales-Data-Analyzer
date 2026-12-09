# Sales Data Analyzer | Python

## Overview

Sales Data Analyzer is a beginner-friendly Python project that loads sales records from a CSV file and demonstrates data exploration, cleaning, aggregation, descriptive statistics, pivot tables, and chart generation.

## Features

- Preview the first five rows, column information, and descriptive statistics.
- Remove duplicate rows and replace missing values with zero.
- Calculate total, average, maximum, and minimum sales.
- Filter records where Sales is greater than 30,000 and sort records by Sales in descending order.
- Group sales by region and calculate sum, mean, and count.
- Split records into separate DataFrames by region and combine DataFrames.
- Create a Region-by-Product pivot table.
- Generate bar, line, and scatter charts.

## Technologies

- Python 3
- pandas
- NumPy
- Matplotlib
- Seaborn

## Project Structure

```text
Python-Sales-Data-Analyzer/
├── README.md
├── sales_data.csv
└── sales_data_analyzer.py
```

## Dataset

The project includes `sales_data.csv` with these columns:

| Column | Description |
|---|---|
| Date | Sales transaction date |
| Product | Product name |
| Region | Sales region |
| Sales | Sales amount |
| Profit | Profit amount |
| Quantity | Units sold |

The script uses these column names directly, so keep the CSV headers unchanged unless you also update the Python code.

## Installation

Run this command in your terminal:

```bash
python -m pip install pandas numpy matplotlib seaborn
```

## Run the Project

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install the required libraries.
4. Run:

```bash
python sales_data_analyzer.py
```

5. Choose an option from the menu to explore or analyze the data.

## Generated Charts

Choose the visualization option in the menu to generate:

- `bar_chart.png` — total sales by product.
- `line_chart.png` — sales values across the records.
- `scatter_chart.png` — relationship between sales and profit.

The chart files are saved in the current working directory.

## Data Preparation Note

The cleaning option removes duplicate rows and fills missing values with zero across the dataset. For a real business dataset, review whether zero is an appropriate replacement for each column before using the cleaned data for decisions.

## Skills Demonstrated

Exploratory data analysis, data cleaning, filtering, sorting, aggregation, grouping, pivot tables, descriptive statistics, and data visualization with Python.

## Author

Parth Patel
