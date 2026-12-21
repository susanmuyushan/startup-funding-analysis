
# Global Startup Funding Analysis

## Project Overview

This project performs end-to-end exploratory data analysis (EDA)
on global startup funding and investment data using Python.

The objective is to identify historical investment patterns across
different funding types, countries, and industry sectors to support
data-driven business decision-making.

## Business Case

The project is based on an investment analysis case study involving
Spark Funds, an asset management company.

The analysis focuses on two business criteria:

- Investment amounts between USD 5 million and USD 15 million per round.
- Countries where English is an official language.

For detailed business requirements and analytical objectives, please refer to:

[Business Case & Requirements (PDF)](./startup_funding_business_case.pdf)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The original investment data is attributed to Crunchbase in the
source training case.

| File | Description |
| --- | --- |
| companies.txt | Company information and industry categories |
| rounds2.csv | Funding rounds and investment amounts |
| mapping.csv | Mapping between industry categories and main sectors |

## Analysis Workflow

### 1. Data Cleaning and Preparation

- Remove unnecessary columns.
- Standardize company identifiers.
- Validate data uniqueness and identify unmatched records.
- Merge company and funding datasets.

### 2. Funding Type Analysis

- Compare venture capital, angel investment, seed funding,
  and private equity.
- Calculate representative investment amounts using descriptive statistics.
- Evaluate funding types against the business criteria.

### 3. Country Analysis

- Aggregate investment amounts by country.
- Rank English-speaking countries by venture capital funding.
- Identify the top three countries for further analysis.

### 4. Sector Analysis

- Extract primary industry categories.
- Transform category mapping data using pandas melt.
- Merge investment records with industry classifications.
- Analyze investment frequency and total investment amounts by sector.

### 5. Investment Analysis

Analyze venture capital funding between USD 5 million and USD 15 million
across the United States, United Kingdom, and India.

### 6. Data Visualization

- Average investment amount by funding type.
- Distribution of investment amounts across funding types.
- Total investment amount by country.
- Leading industry sectors across selected countries.

## Jupyter Notebook

The complete Python implementation, analytical results, and
visualizations are available in the following notebook:

[View Startup Funding Analysis Notebook](./startup_funding_analysis.ipynb)

## Project Structure

    startup-funding-analysis/
    ├── README.md
    ├── .gitignore
    ├── startup_funding_analysis.ipynb
    ├── startup_funding_business_case.pdf
    └── data/
        ├── companies.txt
        ├── rounds2.csv
        └── mapping.csv

## How to Run

1. Clone the repository:

       git clone https://github.com/susanmuyushan/startup-funding-analysis.git

2. Navigate to the project directory:

       cd startup-funding-analysis

3. Install the required Python libraries:

       pip install pandas numpy matplotlib seaborn jupyter

4. Ensure the required datasets are available in the data directory.

5. Open the Jupyter Notebook:

       jupyter notebook startup_funding_analysis.ipynb

6. Run all cells sequentially.

## Skills Demonstrated

- Data Cleaning and Transformation
- Data Integration and Validation
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Data Aggregation and Reshaping
- Business Requirements Analysis
- Data Visualization

## Project Disclaimer

This project is an educational portfolio case study.
The analysis is based on historical funding data and does not
constitute investment advice. Original dataset ownership and
redistribution rights remain with the respective rights holders.
