# Telecom Customer Retention

A four-page dashboard for a California telecom company. It shows who has left, which current customers are most likely to leave, why they left, and where a retention offer should be tested first.

## Business question

Which customers are leaving, and where should the company test a retention offer?

The view covers 7,043 customers. The company-wide churn rate is 26.5%.

## Live dashboard

[Open the interactive dashboard](https://public.tableau.com/views/TelecomCustomerChurn_17974778777040/01ExecutiveSummary)

Use the buttons on each page to move between views. Contract, internet type, age group, and city filters narrow the analysis. Top N Cities changes how many cities appear on the revenue and churn rankings. Selecting a contract filters the heatmap, selecting a churn category highlights related reasons, and selecting a city on the map filters the detail charts.

## Executive Summary

The opening page is the size of the problem: 1,869 customers have already left, month-to-month contracts churn at 45.8%, and month-to-month fiber is the hotspot at 58.8%.

[![Executive Summary](images/01-executive-summary.png)](https://public.tableau.com/views/TelecomCustomerChurn_17974778777040/01ExecutiveSummary)

## Churn Analysis

Customers who left most often name a competitor. Better devices and a better offer lead the list. Price is a much smaller share. The lower row compares churn by contract, payment method, internet type, tenure, and age against the 26.5% company average.

[![Churn Analysis](images/02-churn-analysis.png)](https://public.tableau.com/views/TelecomCustomerChurn_17974778777040/02ChurnAnalysis)

## Revenue and Geography

San Diego churns at 64.9%, far above Los Angeles at 26.6%, and it accounts for a large share of “competitor made a better offer” reasons. The map, city rankings, charge patterns, and contract revenue sit on one page.

[![Revenue and Geography](images/03-revenue-geography.png)](https://public.tableau.com/views/TelecomCustomerChurn_17974778777040/03RevenueandGeography)

## Customers and Services

Among internet customers, churn is 14.6% with online security and 41.8% without it. Premium tech support shows a similar gap. Gender does not separate churn. Customers with longer tenure hold most of the revenue.

[![Customers and Services](images/04-customers-services.png)](https://public.tableau.com/views/TelecomCustomerChurn_17974778777040/04CustomersandServices)

## What to do with it

1. Test a term-contract offer with the 775 month-to-month fiber customers who are still active. Compare renewal against a control group.
2. Review competitive offers in San Diego before spending on a statewide discount. Few customers who left said the price was too high.
3. Trial online security and premium tech support for unprotected month-to-month fiber customers, and measure retention after the trial. The current gap is large, and those subscribers also have longer tenure, so treat it as a test rather than proof that the add-on causes customers to stay.

## Data

- [`data/telecom_customer_churn.csv`](data/telecom_customer_churn.csv): 7,043 customers in a quarter-end snapshot. There is no order date and no churn date, so tenure is months with the company.
- [`data/telecom_zipcode_population.csv`](data/telecom_zipcode_population.csv): population by ZIP, used for customers per 10,000 residents.
- [`data/telecom_data_dictionary.csv`](data/telecom_data_dictionary.csv): field definitions.
