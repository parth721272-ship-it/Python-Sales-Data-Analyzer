# Sales Data Analyzer | Python

## Overview

Sales Data Analyzer is a Python project that loads sales records from a CSV file and demonstrates data exploration, cleaning, aggregation, statistical analysis, and visualization.

## Features

- Explore the dataset using the first rows, data types, and descriptive statistics.
- Remove duplicate rows and handle missing values.
- Calculate total, average, maximum, and minimum sales.
- Search, sort, and filter sales records.
- Group sales by region and calculate summary statistics.
- Split records by region and combine datasets.
- Create pivot tables.
- Generate data visualizations.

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

The input file is `sales_data.csv`. The analysis code expects fields such as `Sales` and `Region`; the README's example schema also uses Date, Product, and Profit. Check the CSV headers before running the program.

## Installation

```bash
python -m pip install pandas numpy matplotlib seaborn
```

## Run

```bash
python sales_data_analyzer.py
```

If the script is run directly, ensure its file path points to the repository's `sales_data.csv`.

## Skills Demonstrated

Exploratory data analysis, data cleaning, aggregation, grouping, pivot tables, descriptive statistics, and visualization with Python.

## Author

Parth Patel
