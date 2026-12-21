
# Global Startup Funding Analysis

## Project Overview

This project performs exploratory data analysis (EDA) on global
startup funding and investment data using Python.

The objective is to analyze investment patterns across different
funding types, countries, and industry sectors to support
data-driven business decision-making.

## Business Objectives

- Compare different funding types and their average investment amounts.
- Identify leading English-speaking countries by venture capital investment.
- Analyze investment distribution across industry sectors.
- Examine venture capital investments within the USD 5–15 million range.
- Visualize investment patterns and summarize analytical findings.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The project uses three input datasets:

| File | Description |
| --- | --- |
| companies.txt | Company information and industry categories |
| rounds2.csv | Funding rounds and investment amounts |
| mapping.csv | Mapping between industry categories and main sectors |

## Analysis Workflow

### 1. Data Cleaning and Preparation

- Remove unnecessary columns.
- Standardize company identifiers.
- Check data uniqueness and missing values.
- Merge company and funding datasets.

### 2. Funding Type Analysis

Compare venture capital, angel investment, seed funding,
and private equity using summary statistics.

### 3. Country Analysis

Identify and compare leading English-speaking countries
based on total venture capital investment.

### 4. Sector Analysis

- Extract primary industry categories.
- Transform category mapping data using pandas melt.
- Merge investment data with industry classifications.
- Analyze investment frequency and total investment amounts.

### 5. Investment Analysis

Analyze venture capital investments between USD 5 million
and USD 15 million across the United States, United Kingdom,
and India.

### 6. Data Visualization

Create visualizations to illustrate:

- Average investment amount by funding type.
- Investment distribution across funding types.
- Total investment amount by country.
- Leading industry sectors by country.

## Project Structure

    startup-funding-analysis/
    ├── README.md
    ├── startup_funding_analysis.ipynb
    └── data/
        ├── companies.txt
        ├── rounds2.csv
        └── mapping.csv

## How to Run

1. Clone this repository.
2. Install the required Python libraries:

       pip install pandas numpy matplotlib seaborn jupyter

3. Place the required datasets in the data directory.
4. Open startup_funding_analysis.ipynb in Jupyter Notebook.
5. Run all cells sequentially.

## Skills Demonstrated

- Data Cleaning and Transformation
- Data Integration
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Data Aggregation and Reshaping
- Business Data Analysis
- Data Visualization

