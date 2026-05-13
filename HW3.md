# HW3 – Data Cleaning and ELT Pipelines

## 1. Objective

Data ingestion and cleaning are critical steps in building reliable machine learning and analytics pipelines. In this assignment, you will ingest data from four different sources, perform data cleaning, and evaluate the compatibility between datasets. You will then use SQL in a cloud-based data processing engine to integrate the datasets and extract meaningful insights.

Through this assignment, you will:
- Clean large, messy datasets
- Load datasets into BigQuery
- Write SQL queries to transform and analyze data
- Perform multi-table joins across datasets
- Compute financial metrics
- Generate analytical plots to visualize insights

All formulas and definitions are provided.

**Requirement:** You **must** run the SQL analysis in **at least one cloud-based data processing engine** (BigQuery or Databricks).

## 2. Datasets
Below are the four datasets that require cleaning before analysis. All analysis in this assignment should be performed within the following time window : ( 01-01-2023 to 03-31-2025)

### Dataset 1: SEC Financial Statement Data
Source: https://www.sec.gov/dera/data/financial-statement-data-sets

This dataset contains financial statement filings submitted by companies to the U.S. Securities and Exchange Commission (SEC). Companies file different financial forms (such as 10-K and 10-Q) that include various financial metrics.

Some important columns in the dataset include:
-	adsh – a unique identifier for each financial filing
-	cik – a unique identifier assigned to each company by the SEC
-   tag – financial metric name
-	value – reported financial value

From this source, download the following quarterly datasets: 2023 Q1, 2024 Q1 , 2025 Q1

Each downloaded ZIP file contains several text files. For this assignment, we will only use the following two files:
-	sub.txt – contains metadata about each filing (company, filing date, form type, etc.)
-	num.txt – contains the numeric financial values reported in the filings

### Converting SEC Files

The files are provided in .txt format and must be converted to CSV or Parquet format before further processing.

Note: SEC .txt files are tab-delimited (\t), not comma-separated.

You should convert these .txt files into CSV format to enable easier data cleaning and processing ( format conversion files present in the repo)

### Dataset 2: Stock Price Data
Use the provided stocks.csv dataset

### Dataset 3: Financial News Dataset
Use the provided news.csv dataset

### Dataset 4: Layoffs Dataset
Use the provided layoffs.csv dataset

## 3. Data Cleaning Requirements
You must implement and document data cleaning steps for all datasets. This may include tasks such as standardizing schemas, cleaning and formatting date fields, and identifying and removing duplicate records.

#### Required Cleaned Tables

You should create the following tables from the raw datasets after completing the data cleaning process ( create cleaned datasets for the 10 companies).

1. annual_revenue :
This table should contain the annual revenue for each company extracted from the SEC dataset.
To construct this table, filter rows where the following conditions are satisfied, and retain revenue values only for the CIKs listed in the cik_ticker_map table.
```sql
form = '10-K'
tag = 'RevenueFromContractWithCustomerExcludingAssessedTax'
qtrs = 4
segments = NULL (empty value)
coreg = NULL (empty value)
```
2.	stock_prices: 
Cleaned stock market data.

3.	company_news :
Cleaned news dataset.

4.	layoffs : 
Cleaned layoffs dataset.

5.	company_ticker_map : 
Mapping between company names and ticker symbols (provided in the repository).

## 4. SQL Tasks

#### Task 1 - Revenue vs Stock Performance: 

Using the annual_revenue and stock_prices tables, analyze the relationship between company fundamentals and stock market performance.

First, compute the average stock closing price for each company during each fiscal year using the stock_prices table. Then join this result with the annual_revenue table using the ticker and fiscal year.

Your final output should contain the following columns:
```
ticker
fiscal_year
revenue
avg_close_price
```
All numeric values should be rounded to four decimal places. The output should be ordered by ticker and fiscal_year.

#### Task 2 - Stock Market Reaction to Layoffs

Using the layoffs, company_ticker_map, and stock_prices tables, evaluate how the market reacts to layoff announcements.

First, map each company in the layoffs table to its corresponding stock ticker using the provided mapping table. Then retrieve the stock closing price on the layoff date for each event.

Next, compute the one-day stock return using the formula:
```
(close_price − previous_day_close) / previous_day_close
```
The previous day’s closing price should be obtained from the stock_prices table.

Your final output should contain the following columns:
```
company
ticker
layoff_date
total_laid_off
close_price
one_day_return
```
All numeric values should be rounded to four decimal places.

## 5. Plots
Provide plots of the below mentioned 

#### Task 1 : News Activity Around Layoff Events

Using the layoffs and company_news datasets, visualize how news activity changes around layoff announcements.

-  Identify layoff dates for each company.
-  Count the number of headlines in a ±3 day window around the layoff date.
-  Create a plot showing headline counts before and after the event.
```
x-axis: days relative to layoff date (-3 to +3)
y-axis: headline_count
```

#### Task 2 : 

Using the annual_revenue and stock_prices tables, visualize the relationship between company financial performance and stock market valuation.

First, compute the average stock closing price for each company for each fiscal year using the stock_prices table. Then join this result with the annual_revenue table using the ticker and fiscal year.

Create a scatter plot where:
- x-axis: annual revenue
- y-axis: average yearly stock closing price
- points: individual companies and fiscal years

Each point should represent one company in a given fiscal year. Clearly label all axes and include a descriptive title.


## 6. What to submit
Submit the below files in the assignment repo link :
1.	Report (0.5–1 page PDF)
Must include:
	-	Cleaning steps performed (bullet list is fine)
	-	Brief pipeline description (what tables you created and why)
	-	Cloud engine used (BigQuery or Databricks)
	-	Any issues faced and how you resolved them
2.	SQL file(s) (.sql)
	-	Queries for Questions 1–2
3.	Plots
	-	Export plots as PNG (or PDF)
	-	Include a short caption for each plot (1–2 sentences)
