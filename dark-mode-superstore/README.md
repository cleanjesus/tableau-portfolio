# Dark Mode Superstore

A dark-theme Tableau dashboard of the Superstore sample data, built around chart types that are easy to miss in a standard bar-and-line layout: a rank chart, an area chart, a waterfall, and a lollipop.

## Business question
How do shipping method, product category, and state rankings explain where Superstore sales and profit come from?

## Data
- [`data/Superstore.csv`](data/Superstore.csv): 9,426 order lines from 2014 through 2017, about $8.95M in sales and $1.31M in profit.
- Tableau's Superstore sample data (public). Same file used in [superstore-sales](../superstore-sales).

## Files
- [`dark-mode-superstore.twbx`](dark-mode-superstore.twbx): packaged Tableau workbook (extract included). This is the Dark Mode Superstore workbook.

The dashboard is titled **Superstore Sales and Profit Overview**. It uses a dark background with white titles.

| View | What it shows |
|---|---|
| State Sales Rankings by Year | Rank chart of states, with a year filter |
| Annual Sales Share by Shipping Method | Area chart of each ship mode's share of sales |
| Profit Contribution by Product Category | Waterfall of profit by department and category |
| Total Sales by Product Category | Lollipop of sales, filtered to the Technology department |

The workbook also contains a Gantt chart, a Mekko chart, and a step chart that are not placed on the dashboard.

## Live dashboard
[View on Tableau Public](https://public.tableau.com/views/SuperstoreSalesandProfitOverview_17973857984180/Dashboard1)

The state rank chart has a year filter. The area chart and waterfall use every order. The lollipop is limited to Technology.

[![Superstore Sales and Profit Overview](images/dashboard.png)](https://public.tableau.com/views/SuperstoreSalesandProfitOverview_17973857984180/Dashboard1)

## Key insights
- Regular Air carries about half of all sales ($4.54M, 50.8%). Its share rose from 37.6% in 2014 to 54.9% in 2017, while Delivery Truck fell from 57.2% to 37.4%.
- Inside Technology, Office Machines lead with $1.22M in sales, followed by Telephones and Communication at $1.14M.
- Telephones and Communication is the strongest profit category at about $298K (a 26% margin). Tables lose about $73K.
- The top state depends on the year filter. California leads 2014 (about $142K). Massachusetts leads 2015, 2016, and 2017.
