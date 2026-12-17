# CECS 450 | Tableau final project | Jesus Santiago

## How to use the assignment sources

Read this file first for Jesus's decisions and implementation plan. Before planning the workbook or auditing submission readiness, read both sources below. For routine work, consult the relevant sections as needed.

- [Canvas assignment](instructions/Canvas.md) contains a searchable transcription with links to all five screenshots. Check the screenshots for disputed wording.
- [Word guidelines](<instructions/Final Project Guidelines.docx>) is the original instructor document. [Guidelines.txt](instructions/Guidelines.txt) is a searchable export. Check the DOCX for exact wording, formulas or table structure.

Instructor originals control assignment requirements if a transcription or this guide differs. Keep instructor text separate from project choices. For example, the fourth dashboard is our plan, and the Canvas penetration formula is an example whose denominator depends on data grain. Cite the source and section for disputed requirements. If an original is unavailable, state what you verified from the local text. Preserve source snapshots and record subsequent decisions here.

## Start here

Build and review a professional, interactive Tableau workbook for a telecom retention team. Help the viewer identify who leaves, what reasons customers report, where churn is concentrated, how revenue varies, and which retention action to test first.

**Use Canvas as the primary blueprint and Final Project Guidelines.docx as a supplementary minimum-requirements checklist. Satisfy both.** This is Jesus's agreed working interpretation. Neither source explicitly supersedes the other.

- Follow Canvas for dashboard structure, required visuals, interactions, grading and submission. Preserve the Word document's additional analytical minimums even when Canvas is silent.
- When requirements cover the same scope, meet the stricter compatible minimum. Keep workbook requirements separate from written summary requirements. If a genuine conflict remains, flag it and continue unaffected work. Apply any later instructor clarification supplied by Jesus.
- Use the four-page plan below unless Jesus changes it. Canvas requires the first three pages and permits more. The fourth page is a design choice to reduce clutter.
- Inspect the current files and existing work before making changes. Preserve raw CSVs and previous workbook versions. When coaching Jesus, give concrete Tableau steps with exact field names, shelf placement, aggregation, filters and a check for the expected result.
- Treat this file as instructions, not evidence of completion. Never invent results, instructor decisions or successful tests.

## Data and calculation checks

Read the files under `data/` relative to this file.

| File | Purpose |
| --- | --- |
| telecom_customer_churn.csv | Customer facts, one row per Customer ID |
| telecom_zipcode_population.csv | Population, one row per Zip Code |
| telecom_data_dictionary.csv | Field definitions for interpretation |

Check data types, missing values, duplicates, inconsistent records and outliers. Document decisions. Distinguish inapplicable services and blank churn reasons for customers who stayed or joined from genuinely missing data. Avoid silently dropping records.

Relate customers to population on Zip Code, many customers to one ZIP. Preserve ZIP formatting. Verify customer counts and revenue before and after combining tables. Use geographic roles or latitude and longitude. Use the dictionary as a reference.

**Unfiltered checks for the supplied CSVs** — 7,043 unique customers, including 4,720 Stayed, 1,869 Churned and 454 Joined. Overall churn is 1,869 / 7,043 = 26.54%. All customer ZIPs match the 1,671 unique population ZIPs. Recheck if the files change.

Create at least five calculated fields. Canvas requires the first four below and either of the last two. Plan to build both of the last two. Dashboard 3 still needs a population-based measure.

1. **Churn Flag** — `IF [Customer Status] = "Churned" THEN 1 ELSE 0 END`
2. **Churn Rate** — `SUM([Churn Flag]) / COUNT([Customer ID])` at verified customer grain. Format as a percentage once. Include Joined in the denominator. For each segment, divide churned customers by all customers in that segment.
3. **Age Group** — suggested bands under 30, 30–44, 45–59 and 60+. Check nulls separately.
4. **Tenure Group** — use clearly labeled, nonoverlapping month ranges covering all observed values.
5. **Revenue per Customer** — `SUM([Total Revenue]) / COUNTD([Customer ID])` after checking for duplicated revenue.
6. **Customer Penetration** — at one mark per ZIP, use `COUNTD([Customer ID]) / MIN([Population])` for positive population. For larger regions count each ZIP's population once. Never sum population repeated across customer rows.

Restrict churn reasons and categories to churned customers. Keep that restriction off churn-rate views. Test filter and action scope so a status selection cannot accidentally turn every rate into 100%. Show counts alongside rates where small groups might mislead.

## Dashboard plan

On **every page**, use a descriptive title, navigation buttons and a short insight box stating what the view shows, the strongest finding and a recommended action. Across the workbook, include at least **five distinct, chart-supported findings and three actionable recommendations**. Quantify comparisons, distinguish reported reasons from associations and avoid causal claims.

### 1. Executive Summary

- Put KPI cards at the top. Word requires at least four. Aim for all seven Canvas examples — total customers, churned customers, churn rate, total revenue, average monthly charge, average tenure and average revenue per customer.
- Donut showing Churned, Stayed and Joined.
- Bar or lollipop showing churn rate by contract.
- Highlight table or heatmap showing churn rate by internet type and contract.

### 2. Churn Analysis

- Churn category breakdown and top 10 churn reasons.
- Show churn rate by each of contract, payment method, internet type, tenure group and age group. Keep contract analysis on both pages 1 and 2.
- Include an advanced class chart here. A ranked lollipop for the top 10 reasons is a good option. Show percentages as well as counts.

### 3. Customer, Revenue and Geographic Analysis

- Interactive customer map by city or ZIP with geographic filtering. Encode customer count, churn rate or revenue using size or color.
- Revenue by city or region and churn rate by city or ZIP.
- Monthly charge versus tenure scatter plot with customer-level marks.
- Total revenue by contract or internet type.
- Box plot of monthly charges by customer status.
- Customer count or churn rate by demographic group.
- Display a population-based measure, such as ZIP penetration, in a clearly labeled view or map tooltip.

### 4. Customer Profile and Service Usage

Use this page to close gaps in the Word checklist. Suggested additions include age distribution, churn by marital status, churn by online security and churn by premium tech support. Compare service subscribers with eligible nonsubscribers. Add billing and financial analysis here or on page 3 as space allows.

## Word document coverage audit

Map each requirement to actual named worksheets and dashboard locations. A view can support multiple analyses when it genuinely answers both questions. The instructions do not specify whether overlapping views receive separate credit. Avoid relying on duplicates to reach a minimum.

| Area | Evidence to verify |
| --- | --- |
| Preparation | Cleaning decisions, types, validated data model and calculations |
| Exploratory analysis | At least 3 views covering numerical distributions, categorical patterns, relationships or outliers |
| Churn | At least 2 views, overall churn KPI, stated denominator and comparison across at least 2 variables |
| Geography | At least 1 interactive map and location filter |
| Demographics | At least 3 views, for example age distribution, churn by age and churn by marital status |
| Service usage | At least 3 views, for example internet type, online security and premium tech support versus churn |
| Billing | At least 3 views covering charges, payment or contracts, with filters to compare customer groups |
| Revenue | At least 2 views plus financial KPIs. Analyze total revenue, charges, refunds, other revenue components, revenue associated with churned customers and group differences. Use tenure for revenue trends because the supplied customer file has no date field. Do not describe historical churned-customer revenue as future losses. |
| Design and storytelling | At least 4 KPIs, 3 filters, 1 linked action, 5 supported findings and 3 recommendations |

## Interaction and design checks

- Provide at least 3 interactive filters. Include geography and enable billing comparisons across groups. City, contract, internet type and age group are practical choices.
- Add at least 1 working parameter, such as a Top N city selector, and at least 1 dynamic title reflecting the selection.
- Add at least 1 filter or highlight action connecting multiple views. Test selection and clearing. Verify navigation between pages and customized explanatory tooltips.
- Use consistent fonts, colors, spacing and alignment. Format currency, counts and percentages correctly. Use meaningful chart titles and selective labels. Avoid clutter and excessive pies. Basic bars, pies and filters alone cannot earn full credit.

## Final submission and review

Canvas closes **Wednesday, December 16, 2026 at 7:00 PM** as displayed in the supplied screenshots.

1. Package all worksheets, dashboards and necessary data in **Santiago_Jesus_CECS450_FinalProject.twbx**. Reopen the package and test data availability, interactions, navigation and readability.
2. Submit a separate **one-page maximum** summary with the main business question, brief analytical approach, three key findings, one recommendation, calculated fields used and interactive features used. Keep the full five findings and three recommendations in the workbook.
3. Prepare a dashboard demonstration covering interactions and key findings. Word lists a final presentation. Canvas does not specify the delivery method. Do not assume a video or slide deck is required.

Canvas rubric weights are data preparation 10, calculations 15, KPIs and executive summary 15, churn depth 20, advanced charts 15, interactivity 15, design 10 and storytelling 10. These total **110** while the assignment header says **100**. Do not assume extra credit or a conversion formula.

When asked to assess readiness, report **Met / Partial / Missing / Unverified** for each requirement, with the worksheet, dashboard or file as evidence. Prioritize fixes by grading impact. Distinguish static inspection from a live Tableau test. State what remains untested before calling the project ready.
