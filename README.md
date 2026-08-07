# RUSH Sales Analysis, 2020 to 2021

Analysis of two years of US sales data for RUSH, a global sportswear and footwear brand. The notebook cleans and combines three raw data files, answers four business questions, and looks at what drove the change between the two years.

## Business questions

1. Which product had the highest dollar sales in 2021?
2. Which state had the highest 2021 dollar sales of women's products?
3. Which state had the highest 2021 dollar sales of men's products?
4. Which retailer purchased the most units in 2021, and in 2020?

## Key findings

| Question | Answer | Value |
| --- | --- | --- |
| Top product, 2021 | Men's Street Footwear | $22.7M |
| Top state, women's products, 2021 | Maine | $2.18M |
| Top state, men's products, 2021 | Delaware | $2.33M |
| Top retailer by units, 2021 | Foot Locker | 1.10M units |
| Top retailer by units, 2020 | Amazon | 318K units |

Dollar sales are calculated as price per unit multiplied by units sold, since the source data has no revenue column.
Each question is answered in its own section with a supporting chart.

## Additional insights

Sales grew from $24.2M in 2020 to $95.9M in 2021, but most of that came from new stores rather than existing ones selling more.

* 81 of the 100 locations selling in 2021 were new that year, and they account for 83% of 2021 sales. The 19 locations selling in both years grew 1.26x.
* 2021 peaked in July at $10.4M and December at $10.3M. 2020 covers only 25 locations, so it is too small a base to treat as a seasonal baseline.
* Online grew from 19% of sales in 2020 to 42% in 2021 and became the largest channel, taking share from both in store and outlet.
* Every region grew. The Northeast leads in dollars at $31.7M, the South grew fastest at seven times its 2020 base, and the Southeast grew slowest at under two times.

Because the store footprint quadrupled between the two years, year over year comparisons reflect expansion as much as underlying performance.

## Data

Three files loaded directly from this repository so the notebook runs without any uploads.

| File | Rows | Contents |
| --- | --- | --- |
| TABLE_SALES_885.csv | 9,648 | One row per order, with date, price, units, margin, and sales method |
| TABLE_RETAILER_885.csv | 110 | Retailer and location for each store, one row per retailer and location |
| TABLE_PRODUCTS_885.csv | 6 | Product names across men's and women's footwear and apparel |

Field definitions are in `RUSH_Data_Dictionary.pdf`.

## How to run

1. Open `GB885_Final_Project_Ashfaq_A.ipynb` in Google Colab using the link at the top of the notebook, or download it and open it in Jupyter.
2. Run all cells from top to bottom. The data loads from this repository over the internet, so no files need to be downloaded first.
3. Requirements: pandas, numpy, matplotlib, and seaborn. All are preinstalled in Colab.

## Data preparation notes

The raw files contained several issues that had to be resolved before the numbers could be trusted. Each decision and its effect on the results is listed below.

| What we found | What we did | Effect on results |
| --- | --- | --- |
| A small number of orders had unreadable or zero quantities | Excluded them as non transactions | 6 of 9,648 orders removed, under 0.1% of sales |
| One order referenced a store that does not exist in the store list | Excluded it | 1 order removed |
| Three orders had a missing or placeholder price | Filled with the typical price for that same store, product, and sales channel | Values in line with comparable orders, no material change to totals |
| Four store records appeared twice with conflicting details | Kept one copy of each and tested both versions | Every answer above holds under either version |
| One sales Method name was misspelled in 20 orders | Standardized the spelling | Corrects channel totals, no change to overall sales |

In total 7 of 9,648 orders were excluded, leaving 9,641 orders.

## Repository contents

| File | Purpose |
| --- | --- |
| `GB885_Final_Project_Ashfaq_A.ipynb` | Full analysis, from data loading through findings |
| `TABLE_SALES_885.csv` | Sales table with orders |
| `TABLE_RETAILER_885.csv` | Retailer and location for each store |
| `TABLE_PRODUCTS_885.csv` | Product names|
| `RUSH_Data_Dictionary.pdf` | Field definitions for each table |
| `README.md` | This overview |
| `.gitignore` | Standard Python and notebook exclusions |
