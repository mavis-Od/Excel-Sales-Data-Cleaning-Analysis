**# Excel Sales Data Cleaning, Analysis and Management Reporting

## Project Overview

This project demonstrates the use of Microsoft Excel 2016 to clean, validate, analyse and report sales data.

The project uses a sample sales dataset for a business scenario called **Krestview Enterprises**. The goal was to transform an initially untidy sales dataset into a structured dataset and produce monthly performance insights to support business decision-making.

## Tools Used

- Microsoft Excel 2016
- Excel formulas
- Data cleaning and validation
- PivotTables
- PivotCharts
- Monthly sales analysis
- Management reporting

## Project Objectives

- Clean and organise raw sales data.
- Identify and remove duplicate transactions.
- Handle missing and inconsistent data.
- Validate quantities and unit prices.
- Calculate sales revenue.
- Analyse monthly sales performance.
- Present findings through charts and a management report.

## Data Cleaning and Preparation

The following activities were completed:

1. Removed unnecessary title rows and unwanted columns.
2. Restructured the dataset into a flat table.
3. Combined first names and surnames into customer names.
4. Standardised mixed date formats.
5. Checked date values to ensure they were recognised as valid Excel dates.
6. Identified and removed four duplicate transaction records.
7. Checked for missing transaction IDs, dates, customer names and product names.
8. Identified invalid unit prices and documented the affected records.
9. Created a revenue column by multiplying quantity by unit price.

## Data Quality Results

| Data Quality Check | Result |
|---|---:|
| Unique transactions | 141 |
| Duplicate records removed | 4 |
| Missing Transaction IDs | 0 |
| Missing Sale Dates | 0 |
| Missing Customer Names | 0 |
| Missing Product Names | 0 |
| Invalid Quantities | 0 |
| Invalid Unit Prices | 5 |

**Data quality note:** Five Notebook Pack transactions contained negative unit prices of -₦500 each. These records were flagged for investigation rather than silently changed.

## Key Business Results

| Performance Indicator | Result |
|---|---:|
| Total Transactions | 141 |
| Total Revenue | ₦91,351,500 |
| Total Units Sold | 675 |
| Highest Revenue Month | May |
| May Revenue | ₦11,901,500 |
| Lowest Revenue Month | September |
| September Revenue | ₦1,033,000 |
| Highest Sales Volume Month | August |
| August Units Sold | 103 |
| Lowest Sales Volume Month | September |
| September Units Sold | 17 |

## Key Business Observations

- May recorded the highest monthly revenue.
- September recorded the lowest revenue and lowest sales volume.
- August recorded the highest number of units sold, although its revenue was below May's.
- The five negative unit-price records require further investigation before the affected revenue figures are relied upon.

## Recommendations

1. Investigate the reasons for September's low sales performance.
2. Examine the products and sales channels that contributed to May's strong revenue.
3. Review August's product mix and pricing to understand why high sales volume did not produce the highest revenue.
4. Investigate the five negative unit-price transactions and confirm whether they represent data-entry errors, refunds or another business transaction type.

## Project Deliverables

- Cleaned Excel sales workbook.
- Monthly sales summary.
- Monthly revenue performance chart.
- Monthly sales volume chart.
- Management report exported as PDF.

## Skills Demonstrated

- Data cleaning and preparation
- Data validation
- Excel formulas
- Duplicate identification and removal
- Date standardisation
- Revenue calculations
- PivotTable analysis
- PivotChart visualisation
- Business reporting
- Data-driven recommendations

## Conclusion

This project demonstrates how Excel can be used to transform raw sales data into meaningful business information. It combines data preparation, validation, analysis and reporting to support better business understanding and decision-making.

*This is a self-directed portfolio project completed for practical learning and demonstration of Excel data analysis skills.***
