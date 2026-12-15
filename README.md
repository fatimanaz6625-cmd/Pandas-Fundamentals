# Pandas-Fundamentals
Tuple is mutable datatype

# Pandas – Python Data Analysis

## Introduction
Pandas is an open-source Python library used for data manipulation, cleaning, and analysis. It provides powerful tools to work with structured data such as tables, CSV files, and Excel spreadsheets.

## Features
- Data manipulation and analysis
- Reading and writing CSV and Excel files
- Handling missing values
- Filtering and sorting data
- Data cleaning
- Grouping and summarizing data
- Working with DataFrames and Series

## Requirements
- Python 3.x
- Pandas library
- Jupyter Notebook or VS Code (optional)

## Installation

Install Pandas using pip:

```bash
pip install pandas
```

## Getting Started

Import Pandas into your Python program:

```python
import pandas as pd
```

### Creating a DataFrame

```python
import pandas as pd

data = {
    'Name': ['Ali', 'Sara', 'Ahmed'],
    'Age': [20, 22, 21],
    'City': ['Lahore', 'Karachi', 'Islamabad']
}

df = pd.DataFrame(data)

print(df)
```

### Reading a CSV File

```python
df = pd.read_csv('data.csv')
print(df)
```

### Basic Data Analysis

```python
print(df.head())
print(df.info())
print(df.describe())
```

## Common Pandas Functions

| Function | Description |
|---|---|
| `pd.read_csv()` | Reads CSV files |
| `pd.read_excel()` | Reads Excel files |
| `df.head()` | Displays first five rows |
| `df.tail()` | Displays last five rows |
| `df.info()` | Shows dataset information |
| `df.describe()` | Provides statistical summary |
| `df.isnull()` | Checks missing values |
| `df.dropna()` | Removes missing values |
| `df.fillna()` | Fills missing values |
| `df.sort_values()` | Sorts data |
| `df.to_csv()` | Saves data to CSV |

## Learning Objectives
- Understand Pandas fundamentals.
- Learn Series and DataFrames.
- Perform data cleaning.
- Analyze datasets.
- Work with CSV and Excel files.

## Author
**Fatima Naz**
