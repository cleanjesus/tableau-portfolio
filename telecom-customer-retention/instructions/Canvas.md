# Final Project

> Manual transcription of the Canvas assignment from five screenshots provided December 15, 2026. Overlapping text appears once. Page controls omitted and formatting normalized. Original images require access to Jesus's ChatGPT account.
>
> [Screenshot 1](https://chatgpt.com/library?file_id=libfile_c731329016348191ac8a429cc4a1a2bb&account_id=personal) · [Screenshot 2](https://chatgpt.com/library?file_id=libfile_eb46614774c881919317f0d11774ac51&account_id=personal) · [Screenshot 3](https://chatgpt.com/library?file_id=libfile_bab3f67698e881919cf2122df35358c7&account_id=personal) · [Screenshot 4](https://chatgpt.com/library?file_id=libfile_ed42bf8641708191b88fea878eed4366&account_id=personal) · [Screenshot 5](https://chatgpt.com/library?file_id=libfile_a17e38ccdb508191a34a40ca3f3db936&account_id=personal)

Due: Wed Dec 16, 2026 7:00pm  
100 Points Possible  
Unlimited Attempts Allowed  
Available until Dec 16, 2026 7:00pm

## CECS 450 Data Visualization, Fall 2026 | Final Project

### Interactive Telecom Customer Churn Dashboard

Your task is to create a professional, interactive Tableau dashboard that helps a business understand:

**Who is churning? Why are they churning? Where are they located? What factors are connected to churn and revenue?**

This project should not be a collection of random charts. Your dashboard must tell a clear data story and help the viewer make decisions.

## Required Dataset

You will use:

1. telecom_customer_churn.csv
2. telecom_zipcode_population.csv
3. telecom_data_dictionary.csv

You may join the customer churn data with the ZIP code population file using Zip Code.

## Final Dashboard Requirements

Your final Tableau workbook must include at least 3 dashboard pages:

1. Executive Summary Dashboard
2. Churn Analysis Dashboard
3. Customer / Revenue / Geographic Analysis Dashboard

You may create more than 3 dashboards if needed.

### Dashboard 1: Executive Summary

This should look like a professional business dashboard.

At the top, include KPI cards / nice summary boxes, such as:

- Total Customers
- Churned Customers
- Churn Rate
- Total Revenue
- Average Monthly Charge
- Average Tenure
- Average Revenue per Customer

Use formatting: large numbers, clean labels, consistent colors, and icons/shapes if appropriate.

Required visuals:

- Donut chart showing customer status: Churned, Stayed, Joined
- Bar or lollipop chart showing churn rate by contract type
- Highlight table or heatmap showing churn rate by internet type and contract
- Short written insight box explaining the most important finding

### Dashboard 2: Churn Analysis

This dashboard should explain why customers churn.

Required visuals:

- Churn Category breakdown
- Top 10 churn reasons
- Churn rate by contract type
- Churn rate by payment method
- Churn rate by internet type
- Churn rate by tenure group
- Churn rate by age group

You must include at least one advanced chart from class, such as:

- Lollipop chart
- Donut chart
- Highlight table
- Bump chart
- Treemap
- Box plot
- Parameter-driven bar chart
- Dynamic ranking chart
- BAN/KPI cards
- Dashboard navigation buttons

Students should not only show counts. You must calculate and display rates or percentages, especially churn rate.

Example calculated field:

    Churn Flag =
    IF [Customer Status] = "Churned" THEN 1 ELSE 0 END

    Churn Rate =
    SUM([Churn Flag]) / COUNT([Customer ID])

### Dashboard 3: Customer, Revenue, and Geographic Analysis

This dashboard should help the viewer understand customer value and location.

Required visuals:

- Map of customers by city or ZIP code
- Revenue by city or region
- Churn rate by city or ZIP code
- Monthly charge vs. tenure scatter plot
- Total revenue by contract or internet type
- Box plot of monthly charges by customer status
- Customer count or churn rate by demographic group

Use the population file to create one meaningful population-based measure, such as:

    Customer Penetration =
    COUNT([Customer ID]) / SUM([Population])

or compare customer concentration by ZIP code.

## Required Interactivity

Your dashboard must include:

- At least 3 filters
- At least 1 parameter
- At least 1 dashboard action
- At least 1 dynamic title
- At least 1 tooltip with meaningful explanation
- Navigation buttons between dashboards

Suggested filters:

- Customer Status
- Contract
- Internet Type
- Payment Method
- City
- Age Group
- Gender
- Married
- Offer

Suggested parameter ideas:

- Choose metric: Customer Count, Churn Rate, Total Revenue, Average Monthly Charge
- Choose dimension: Contract, Internet Type, Payment Method, Gender, City
- Top N selector for cities or churn reasons
- Toggle between count and percentage

## Required Calculated Fields

Students must create at least 5 calculated fields, including:

1. Churn Flag
2. Churn Rate
3. Age Group
4. Tenure Group
5. Revenue per Customer or Customer Penetration

Example:

    Age Group =
    IF [Age] < 30 THEN "Under 30"
    ELSEIF [Age] < 45 THEN "30–44"
    ELSEIF [Age] < 60 THEN "45–59"
    ELSE "60+"
    END

## Design Expectations

Your dashboard should look polished and professional.

You must:

- Use consistent colors
- Avoid clutter
- Use meaningful chart titles
- Format numbers properly
- Use percentages where appropriate
- Add labels only when useful
- Use white space
- Align objects carefully
- Avoid too many pie charts
- Use charts that answer specific business questions

Do not submit a dashboard with only basic bar charts and pie charts.

## Storytelling Requirement

Each dashboard must include a short insight box answering:

- What does this dashboard show?
- What is the most important finding?
- What action would you recommend?

Example:

“Customers on month-to-month contracts show the highest churn rate, especially among fiber optic users. This suggests that retention efforts should focus on month-to-month customers with high monthly charges.”

## Final Submission

Submit a Tableau Packaged Workbook:

`LastName_FirstName_CECS450_FinalProject.twbx`

Also submit a short written summary, 1 page maximum, including:

1. Main business question
2. Three key findings
3. One recommendation
4. List of calculated fields used
5. List of interactive features used

## Grading Rubric

| Category | Points |
| --- | ---: |
| Data preparation and joins | 10 |
| Calculated fields | 15 |
| KPI cards / executive summary | 15 |
| Churn analysis depth | 20 |
| Advanced charts | 15 |
| Interactivity: filters, parameters, actions | 15 |
| Design and formatting | 10 |
| Storytelling and written insights | 10 |
| Total | 110 |

**Warning:** A project that only contains basic bar charts, pie charts, and filters will not receive full credit. The goal is to build a meaningful, interactive, professional dashboard that uses the advanced visualization techniques covered in class.
