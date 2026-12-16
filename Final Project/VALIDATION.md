# Requirement matrix

Status values mean:

- **Planned** — the plan says where this will be built. It is not built.
- **Verified (data only)** — checked against the CSVs with Python on December 15, 2026. Not yet confirmed inside Tableau.
- **Met** — seen in the Tableau workbook or in a submitted file. P-07 covers only document preservation.

Do not change a row to Met until the worksheet or file in the evidence column has been opened and the check has been repeated. Planning text is not evidence of completion.

Sources:

- Canvas — `instructions/Canvas.md`, transcribed from the five assignment screenshots.
- Word — `instructions/Final Project Guidelines.docx` (text matches `instructions/Guidelines.txt`).
- Plan — `PROJECT_PLAN.md`.

The Canvas screenshots themselves were not reopened. Rows that depend on a screenshot wording carry that limit in the evidence column.

---

## Canvas dashboard requirements

| ID | Requirement | Source and section | Planned implementation | Dashboard or worksheet | Status | Verification evidence |
| --- | --- | --- | --- | --- | --- | --- |
| C-01 | Help a business see who is churning, why, where, and which factors connect to churn and revenue. The workbook must tell a decision story | Canvas, opening brief | Four-page story in plan sections 1 and 6. Findings F1–F5 and recommendations 1–3 | All four dashboards | Planned | Not built |
| C-02 | Use the customer file, the ZIP population file, and the data dictionary | Canvas, Required Dataset | Customers related to ZIP Population. Dictionary connected as an unused data source | Data sources | Met | Dec 15 Tableau screenshots show the related tables and separate dictionary source |
| C-03 | Join or relate customers to population on Zip Code | Canvas, Required Dataset | Many-to-one relationship on Zip Code. Both fields stored as strings | Data model | Met | Dec 15 relationship screenshot shows text ZIP equality, Many to One, Some records match on both sides. Served population 33,556,890 confirmed |
| C-04 | At least three dashboard pages, named as an executive summary, a churn analysis, and a customer / revenue / geographic analysis. More pages are allowed | Canvas, Final Dashboard Requirements | Four fixed-size dashboards. The fourth is a project decision | `01 Executive Summary`, `02 Churn Analysis`, `03 Revenue and Geography`, `04 Customers and Services` | In progress | D1 and D2 saved at 1500 × 1000. D3 and D4 pending. |
| C-05 | Executive page uses KPI cards. Listed examples: total customers, churned customers, churn rate, total revenue, average monthly charge, average tenure, average revenue per customer | Canvas, Dashboard 1 | All seven examples, as separate BAN sheets | `KPI Customers`, `KPI Churned`, `KPI Churn Rate`, `KPI Total Revenue`, `KPI Avg Monthly Charge`, `KPI Avg Tenure`, `KPI Revenue per Customer` | Met | All seven original KPI sheets visible on 01 Executive Summary with correct rounded figures. Fixed 1,500 × 1,000 verified in Book1.twb. All seven cards readable at 1,500 × 1,000. |
| C-06 | Donut of customer status: Churned, Stayed, Joined | Canvas, Dashboard 1 | One donut. Only pie-family chart in the workbook | `D1 Status Mix` | Met | Dec 15 screenshot shows Churned 1,869, Stayed 4,720 and Joined 454. 9:36 PM screenshot confirms center 7,043 and four marks with 26.5%, 67.0%, 6.4%. Latest saved sheet includes percentage calculation. Placed. All status labels and center total readable at 400 px. |
| C-07 | Bar or lollipop of churn rate by contract | Canvas, Dashboard 1 | Horizontal bar | `D1 Churn by Contract` | Met | Dec 15 screenshot and Book1.twb verify worksheet, 45.84%, 10.71%, 2.55% and 26.54% benchmark. Placed. All rates readable. Resized to 560 px. |
| C-08 | Highlight table or heatmap of churn rate by internet type and contract | Canvas, Dashboard 1 | Highlight table, rate on text and color | `D1 Internet by Contract` | Met | Dec 15 9:54 PM screenshot matches all 12 CSV rates and Fiber Optic × Month-to-Month tooltip (58.82%). Saved in Book1.twb. Placed. All 12 rates readable at 524 px. |
| C-09 | Short written insight on the executive page | Canvas, Dashboard 1 | Insight tile, copy in plan section 6 | `01 Executive Summary` | Met | Saved unfiltered finding and recommendation verified. Month-to-month fiber 1,107/1,882 churned, 775 remaining. Check text size in presentation mode. |
| C-10 | Churn category breakdown | Canvas, Dashboard 2 | Horizontal bar, share of churned customers, permanent Churned filter | `D2 Churn Category` | Met | Python: Competitor 841, Dissatisfaction 321, Attitude 314, Price 211, Other 182. Dec 15 screenshot matches all five percentages. Saved filter confirmed Churned. Dec 16 1:48 PM D2 placement verified. Tooltip verified at 841 (45.0%). |
| C-11 | Top 10 churn reasons | Canvas, Dashboard 2 | Sort counts descending, use Reason Share and late INDEX filter per §4 | `D2 Top Reasons` | Met | Python top two: better devices 313, better offer 311. All 1,512/1,869 (80.90%). Month-to-Month target 1,342/1,655. Dec 15 screenshot confirms unfiltered ten bars, 80.90% and 16.75% first. Saved lollipop and screenshot confirmed at 10:25 PM. Dec 16 1:48 PM D2 placement verified. Dec 16 1:54 PM circle spacing improved. Month-to-Month matches CSV for all ten shares (1,342 of 1,655). |
| C-12 | Churn rate by contract on the churn page as well as the executive page | Canvas, Dashboard 2 | Separate sheet from the executive bar so filters do not bleed | `D2 Churn by Contract` | Met | Book1.twb confirms dimension, churn rate and benchmark. Fixed 0–100% verified. D2 placement verified Dec 16 1:54 PM. |
| C-13 | Churn rate by payment method | Canvas, Dashboard 2 | Rate bar with counts in the tooltip | `D2 Churn by Payment` | Met | Book1.twb confirms dimension, churn rate and benchmark. Fixed 0–100% verified. D2 placement verified Dec 16 1:54 PM. |
| C-14 | Churn rate by internet type | Canvas, Dashboard 2 | Rate bar using `Internet Type (Clean)`, including No Internet | `D2 Churn by Internet` | Met | Book1.twb confirms dimension, churn rate and benchmark. Fixed 0–100% verified. D2 placement verified Dec 16 1:54 PM. |
| C-15 | Churn rate by tenure group | Canvas, Dashboard 2 | Rate bar plus a caption on the 1–3 month band | `D2 Churn by Tenure` | Met | Book1.twb confirms dimension, churn rate and benchmark. Fixed 0–100% verified. D2 placement verified Dec 16 1:54 PM. Dec 16 2:21 PM. Saved footer and screenshot confirm 454 Joined, zero Stayed caveat and overall 38.77% versus 9.51% comparison. |
| C-16 | Churn rate by age group | Canvas, Dashboard 2 | Rate bar, Canvas age bands | `D2 Churn by Age` | Met | Book1.twb confirms dimension, churn rate and benchmark. Fixed 0–100% and corrected title and tooltip verified. D2 placement verified Dec 16 1:54 PM. |
| C-17 | At least one advanced chart from the class list (lollipop, donut, highlight table, bump, treemap, box plot, parameter-driven bar, dynamic ranking, BAN, navigation) | Canvas, Dashboard 2 and the advanced-chart warning | Donut, highlight table, reason lollipop, box plot, Top N city bars, BANs, and navigation. Bump chart omitted because the file has no time periods. Treemap omitted because ranked reasons read more clearly as a lollipop | Several worksheets; the graded showcase is `D2 Top Reasons` | Met | Lollipop placed on D2 with four competitor reasons highlighted Dec 16 2:16 PM. |
| C-18 | Show rates or percentages, especially churn rate, not only counts | Canvas, Dashboard 2 | Churn Rate on every comparison bar. Reason charts use share of churners and say so | D1 and D2 rate sheets, D3 city churn, D4 rate sheets | Planned | Not built |
| C-19 | Churn Flag and Churn Rate follow the published structure: flag is 1 when status is Churned; rate is churned divided by customers | Canvas, Dashboard 2 example | Formulas in plan section 4. Rate stored as a ratio and formatted as a percentage. Denominator uses `COUNTD` | Calculated fields | Planned | Saved workbook and ZZ Validation confirm 1,869/7,043 = 26.54% |
| C-20 | Map of customers by city or ZIP | Canvas, Dashboard 3 | Symbol map of city centroids | `D3 Customer Map` | Planned | Dec 15 screenshot shows 1,106 marks and correct San Diego tooltip. Saved map verified with all 1,626 served ZIPs and customized tooltip. Visual null check and dashboard actions pending |
| C-21 | Revenue by city or region | Canvas, Dashboard 3 | Top N cities by customer count, bar length = revenue | `D3 Rev by City` | Worksheet verified | Ten cities total $3,386,749.71. Los Angeles $852,725.23 and San Diego $738,416.01 match CSV. Dashboard placement pending. |
| C-22 | Churn rate by city or ZIP | Canvas, Dashboard 3 | Same Top N city set, sorted by churn rate, with the 26.5% reference line | `D3 Churn by City` | Worksheet verified | Ten rates match at N=10. San Diego 64.91% (185/285), Los Angeles 26.62% (78/293). Benchmark 26.54%. Dashboard placement pending. |
| C-23 | Scatter of monthly charge versus tenure | Canvas, Dashboard 3 | One mark per customer, `Valid Monthly Charge` by `Tenure in Months`, color = status | `D3 Charge vs Tenure` | Worksheet verified | Saved customer detail, status color and non-null valid charge filter. Screenshot confirms 6,923 marks. Dashboard fit pending. |
| C-24 | Total revenue by contract or by internet type | Canvas, Dashboard 3 | Revenue by contract. Internet revenue is cited from the data profile and is not a second chart | `D3 Revenue by Contract` | Worksheet verified | Three bars match CSV, totaling $21,371,131.69. Two Year tooltip verified. Dashboard placement pending. |
| C-25 | Box plot of monthly charges by customer status | Canvas, Dashboard 3 | Box plot of `Valid Monthly Charge` | `D3 Charge by Status` | Worksheet verified | Per-cell boxes and customer detail saved. Joined tooltip matches $44.00. CSV medians for Churned and Stayed are $79.65 and $66.40. |
| C-26 | Customer count or churn rate by a demographic group | Canvas, Dashboard 3 | Churn rate by dependents group | `D3 Churn by Dependents` | Worksheet verified | No dependents 1,763/5,416 (32.55%). With dependents 106/1,627 (6.52%). Benchmark 26.54%. Dashboard placement pending. |
| C-27 | One meaningful population-based measure, such as customers divided by population | Canvas, Dashboard 3 | Customers per 10,000 residents as a KPI. Penetration, population, and customer count in the map tooltip. Population summed once per ZIP | `KPI Customers per 10k`, `D3 Customer Map` tooltip | In progress | KPI Customers per 10k selects all 1,626 customer ZIPs. CSV gives 7,043 / 33,556,890 × 10,000 = 2.1. Map tooltip previously checked. Dashboard testing pending. |

## Canvas interactivity, calculations, design, story, submission

| ID | Requirement | Source and section | Planned implementation | Dashboard or worksheet | Status | Verification evidence |
| --- | --- | --- | --- | --- | --- | --- |
| C-28 | At least three filters | Canvas, Required Interactivity | Contract, Internet Type, Age Group, and City. Apply-to list in plan section 7. Customer Status is intentionally not a quick filter | D2, D3, D4 | In progress | Dec 16 2:09 PM. Three multi-select controls each scoped to six D2 sheets per §7. Month-to-Month passed. Internet and Age live tests pending. |
| C-29 | At least one parameter | Canvas, Required Interactivity | `Top N Cities`, values 5, 10, 15, 20, default 10 | `D3 Rev by City`, `D3 Churn by City` | Partially verified | Saved parameter and COUNTD customer filter verified at 10. Churn sheet also verified at 10. Live test at 5 pending. |
| C-30 | At least one dashboard action | Canvas, Required Interactivity | Four actions: contract filter to the heatmap, category highlight to reasons, map highlight to city bars, map filter to scatter, box, contract revenue, and dependents | Plan section 7 | Met | D1 saved Contract filter targets heatmap only. Month-to-Month selection verified with four cells and stable KPIs and donut. Auto-clear configured, live reset pending. D2 category highlight targets only Top Reasons. Competitor selection verified. |
| C-31 | At least one dynamic title | Canvas, Required Interactivity | City titles bound to the parameter | Both D3 city bars | Partially verified | Revenue title bound to parameter and displays 10. Churn sheet also verified at 10. Live test at 5 pending. |
| C-32 | At least one tooltip with a meaningful explanation | Canvas, Required Interactivity | Rewritten tooltip on every worksheet. Map tooltip includes the penetration definition | All worksheets in plan section 6 | Planned | Not built |
| C-33 | Navigation buttons between dashboards | Canvas, Required Interactivity | Navigation objects on every page | All four dashboards | Planned | Not built |
| C-34 | At least five calculated fields, including Churn Flag, Churn Rate, Age Group, Tenure Group, and either Revenue per Customer or Customer Penetration | Canvas, Required Calculated Fields | Both of the either/or fields, plus the cleaning and LOD fields in plan section 4 | Data pane | Met | Five required fields visible Dec 15. ZZ Validation confirmed $3,034.38 per customer on Dec 15 at 7:49 PM. |
| C-35 | Consistent colors, meaningful titles, formatted numbers and percentages, selective labels, white space, careful alignment, few pies, charts chosen for a question | Canvas, Design Expectations | Design system in plan section 5. One donut only | All dashboards | Planned | Not built |
| C-36 | Each dashboard has an insight box: what it shows, the main finding, and a recommended action | Canvas, Storytelling Requirement | Overall findings label on all four tiles, §6 | All four dashboards | Planned | Not built |
| C-37 | Submit a packaged workbook named `LastName_FirstName_CECS450_FinalProject.twbx` | Canvas, Final Submission | `Santiago_Jesus_CECS450_FinalProject.twbx`, reopened from outside the project folder before submit | Submission file | Planned | File does not exist |
| C-38 | Separate written summary, one page maximum: business question, three findings, one recommendation, calculated fields, interactive features | Canvas, Final Submission | Draft in plan section 8.F. Write it only after Tableau totals match the validation targets | Summary document, not yet created | Planned | Not written |

## Canvas grading rubric

The category rows sum to 110. The assignment header says 100 points. No rescaling is assumed. Each row is covered by the build; none is complete.

| ID | Requirement | Source and section | Planned implementation | Dashboard or worksheet | Status | Verification evidence |
| --- | --- | --- | --- | --- | --- | --- |
| R-01 | Data preparation and joins, 10 points | Canvas, Grading Rubric | Relationship, string ZIP codes, documented nulls, 120 invalid prices kept in the file and removed from charge stats, validation sheet | Data model, `ZZ Validation` | Planned | Python checks done. Tableau not opened |
| R-02 | Calculated fields, 15 points | Canvas, Grading Rubric | Required five, plus penetration, valid charge, groups, overall rate LOD, historical churned revenue, customers per 10,000 | Data pane | Planned | Formulas in the plan only |
| R-03 | KPI cards and executive summary, 15 points | Canvas, Grading Rubric | Seven KPIs, donut, contract bar, heatmap, insight | `01 Executive Summary` | Planned | Not built |
| R-04 | Churn analysis depth, 20 points | Canvas, Grading Rubric | Category, top 10 reasons, five rate comparisons, denominator written on the KPI and the tenure caption | `02 Churn Analysis` | Planned | Not built |
| R-05 | Advanced charts, 15 points | Canvas, Grading Rubric | Lollipop, donut, highlight table, box plot, parameter-driven Top N bars, BANs, navigation | See C-17 | Planned | Donut, heatmap and lollipop worksheets verified. Dashboard review pending. |
| R-06 | Interactivity: filters, parameters, actions, 15 points | Canvas, Grading Rubric | Four filters, one parameter, four actions, dynamic titles, tooltips, navigation | Plan section 7 | Planned | Not built |
| R-07 | Design and formatting, 10 points | Canvas, Grading Rubric | Section 5 layout acceptance check, 0–100% rate bars, N = 5 through 20 | All dashboards | Planned | Not built |
| R-08 | Storytelling and written insights, 10 points | Canvas, Grading Rubric | Four insight boxes, five findings, three recommendations, one-page summary | Dashboards and summary | Planned | Not built |
| R-09 | Point-total mismatch: rubric 110 versus header 100 | Canvas header and Grading Rubric | Build every rubric category. Do not drop work because of the 10-point gap, and do not label the project extra credit | — | Verified (data only) | Both numbers are in `instructions/Canvas.md`. No instructor conversion rule is in the local files |

## Word guidelines

| ID | Requirement | Source and section | Planned implementation | Dashboard or worksheet | Status | Verification evidence |
| --- | --- | --- | --- | --- | --- | --- |
| W-01 | Import the dataset into Tableau | Word §1 | Import both analysis CSVs and the dictionary | Data sources | Planned | Not imported |
| W-02 | Identify and handle missing values, duplicates, and inconsistent records | Word §1 | Handling table in plan section 2. No rows deleted. Negative monthly charges set to null only inside `Valid Monthly Charge` | Calculated fields, captions | Verified (data only) | Python profile in plan section 2. ZZ Validation shows 6,923 valid charges, raw average $63.60 and cleaned $64.79. ZZ Group Validation Dec 15 8:11 PM confirms all 8 internet × dependent cells including 1,526 No Internet. Other cleaning checks pending |
| W-03 | Verify and correct data types | Word §1 | ZIP as string, IDs as dimensions, charges as numbers, lat/long as geographic numbers | Data source pane | Planned | Python dtypes recorded. Tableau types not set |
| W-04 | Create calculated fields and measures | Word §1 | Plan section 4 | Data pane | Planned | Not created in Tableau |
| W-05 | Structure the data for analysis | Word §1 | Relationship at the correct grain. Reason views filtered to churned customers. Service views that compare add-ons filtered to internet customers | Data model and worksheet filters | Planned | Not built |
| W-06 | At least three exploratory visualizations | Word §2 | Age histogram, monthly-charge box plot, charge-versus-tenure scatter | `D4 Age Distribution`, `D3 Charge by Status`, `D3 Charge vs Tenure` | Worksheets verified | Scatter, box plot and age histogram verified. Five-year bins, 14 bars and 7,043 customers. Dashboard placement pending. |
| W-07 | Analyze numerical distributions such as age, tenure, monthly charges, and total charges | Word §2 | Age histogram, tenure rate and revenue bars, box plot, scatter. Total charges are not a separate histogram because they move with tenure (correlation 0.85); the scatter and the tenure revenue bar carry that relationship | Those worksheets | In progress | Tenure and valid charges plotted for 6,923 customers. Monthly charges also plotted by status. Other distribution checks pending. |
| W-08 | Explore categorical variables such as gender, marital status, and contract | Word §2 | Gender, marital, and contract charts | `D4 Churn by Gender`, `D4 Churn by Marital`, contract sheets | Planned | Python rates recorded. Charts not built |
| W-09 | Identify patterns, relationships, or outliers | Word §2 | Findings F1–F5. Box plot for charge shape. Document that valid monthly charge has no IQR outliers and that 120 negative prices are data errors | Box plot, insight boxes, `ZZ Validation` | In progress | Box plot saved. CSV confirms zero valid charge outliers within each status at 1.5 IQR. Insight boxes pending. |
| W-10 | Visualization of customer status | Word §3 | Donut | `D1 Status Mix` | Planned | Not built |
| W-11 | Visualization of churn categories or reasons | Word §3 | Category bar and reason lollipop | `D2 Churn Category`, `D2 Top Reasons` | Planned | Not built |
| W-12 | Overall churn rate as a KPI | Word §3 | Churn Rate BAN | `KPI Churn Rate` | Met | Book1.twb uses SUM(Churn Flag) / COUNTD(Customer ID), one decimal. Baseline 26.54% displays as 26.5%. |
| W-13 | Churn related to at least two other variables | Word §3 | Contract, payment, internet, tenure, age, city, dependents, security, tech support, paperless | Multiple sheets | Worksheet evidence verified | D2 contract and D3 dependents show churn rates by two variables. |
| W-14 | Churn-rate denominator defined | Word §3 | Denominator is all 7,043 customers, including Joined. Caption on the KPI and on the tenure chart. Tooltip states the definition | `KPI Churn Rate`, `D2 Churn by Tenure` | Planned | Definition chosen and tested in Python (26.54% with Joined, 28.4% without). Not placed in Tableau |
| W-15 | At least one interactive geographic map | Word §4 | Symbol map with highlight and filter actions and a city filter | `D3 Customer Map` | Planned | Dec 15 screenshot shows 1,106 marks and correct San Diego tooltip. Saved map verified with all 1,626 served ZIPs and customized tooltip. Visual null check and dashboard actions pending |
| W-16 | Customer distribution across cities, ZIP codes, or regions | Word §4 | City marks. Tooltip includes ZIP count. No handmade region group, because the file has no county field | `D3 Customer Map` | Planned | 1,106 cities and 1,626 ZIPs verified in Python |
| W-17 | Use latitude and longitude or Tableau geographic roles | Word §4 | `AVG(Latitude)` and `AVG(Longitude)`, plus State = California and a ZIP geographic role | `D3 Customer Map` | Planned | Coordinate ranges verified (California). Map not built |
| W-18 | Color or size encodes customer count, churn rate, or revenue | Word §4 | Size = customers, color = churn rate | `D3 Customer Map` | Planned | Not built |
| W-19 | Geographic filters for specific locations | Word §4 | Searchable City filter, plus clicking the map | D3 | Planned | Not built |
| W-20 | At least three demographic visualizations | Word §5 | Age distribution, churn by age, churn by marital status, churn by gender, churn by dependents | `D4 Age Distribution`, `D2 Churn by Age`, `D4 Churn by Marital`, `D4 Churn by Gender`, `D3 Churn by Dependents` | In progress | D2 age, D3 dependents and D4 age histogram verified. Marital rates verified. Marital tooltip fixed. Gender rates verified. Gender title and tooltip corrected. |
| W-21 | Show which demographic groups are more likely to have churned | Word §5 | Age 60+ at 35.4%, unmarried at 33.0%, no dependents at 32.6%. Gender is shown because it does not separate the base | Those demographic sheets and D2/D4 insights | In progress | D3 shows 32.55% versus 6.52%. D4 unmarried 1,200/3,641 and married 669/3,402 verified. Female 26.92% and Male 26.16% verified. Gender labels corrected. Insights pending. |
| W-22 | At least three service-usage visualizations | Word §6 | Internet type, online security, premium tech support | `D2 Churn by Internet`, `D4 Churn by Security`, `D4 Churn by Tech Support` | In progress | All three sheets built. Tooltip spelling verified. Dashboard placement pending. |
| W-23 | Relate service subscriptions to churn | Word §6 | Security and tech-support charts are limited to internet customers so “No” identifies internet customers without the add-on. Tooltips include tenure | D4 service sheets | In progress | Internet Service = Yes verified. Security No 1,461/3,498, Yes 295/2,019. Tech support No 1,446/3,473, Yes 310/2,044. Both sheets show AVG tenure. Security tooltip and premium service name corrected. Average Tenure (Months) corrected on tech support. |
| W-24 | At least three billing visualizations | Word §7 | Contract, payment method, monthly charge by status, paperless billing, and the charge-versus-tenure scatter | D1/D2 contract sheets, `D2 Churn by Payment`, `D3 Charge by Status`, `D4 Churn by Paperless`, `D3 Charge vs Tenure` | In progress | Contract, payment, scatter and box plot saved. Paperless verified with no filters. Yes 33.57% (1,400/4,171), $73.60 valid average. No 16.33% (469/2,872). Dashboard placement pending. |
| W-25 | Filters to compare billing across customer groups | Word §7 | D3 scatter and box use Contract, Internet Type and City. D4 paperless uses Contract and Age Group | Plan section 7 | Planned | Not built |
| W-26 | Calculate and display total revenue | Word §8 | Separate revenue KPI sheets on pages 1 and 3 | `KPI Total Revenue`, `D3 KPI Total Revenue` | In progress | KPI Total Rev and D3 KPI Total Rev independently use SUM(Total Revenue). CSV total $21,371,131.69. Dashboard testing pending. |
| W-27 | Analyze total charges, total refunds, and other revenue components | Word §8 | Component bar: charges, long-distance charges, extra data, refunds, with the revenue identity in the title | `D4 Revenue Components` | Met | D4 Revenue Components verified in saved workbook and screenshot. $16,060,725.24 + $5,275,906.10 + $48,320.00 − $13,819.65 = $21,371,131.69. All 7,043 CSV rows reconcile. Check label fit during assembly. |
| W-28 | Compare revenue across groups, services, or contracts | Word §8 | Revenue by contract and revenue by customer status. Fiber’s 58.1% revenue share is a data finding used in the page 1 insight; the chart for service revenue is the contract chart plus the fiber cell of the heatmap | `D3 Revenue by Contract`, `D4 Revenue by Status` | In progress | D3 Revenue by Contract verified. D4 status bars verified. Dashboard placement pending. |
| W-29 | Analyze revenue associated with churned customers | Word §8 | Historical churned-revenue KPI and revenue-by-status bar. Copy calls it collected revenue | `KPI Churned Revenue`, `D4 Revenue by Status` | In progress | KPI Churned Rev saved with status condition. CSV gives $3,684,459.82. D4 churned bar matches KPI. Dashboard testing pending. |
| W-30 | Time-series of revenue if a date exists; otherwise revenue by tenure or another meaningful dimension | Word §8 | No date field in the customer file. Revenue by tenure group | `D4 Revenue by Tenure` | Worksheet verified | Five ascending tenure groups match CSV and total $21,371,131.69. No calendar date in source. Dashboard placement pending. |
| W-31 | Financial KPIs | Word §8 | Total revenue, revenue per customer, historical churned revenue, average monthly charge | KPI sheets | In progress | Financial KPI sheets saved, including separate D3 revenue sheets. CSV revenue per customer $3,034.38. Dashboard testing pending. |
| W-32 | Clear descriptive dashboard title on the final dashboard | Word §9 | Custom titles on all four pages | All dashboards | Planned | Not built |
| W-33 | At least four KPI indicators | Word §9 | Seven on page 1 | Page 1 KPI row | Planned | Seven worksheets verified in Book1.twb. Placement pending. |
| W-34 | At least three interactive filters | Word §9 | Same four filters as C-28 | D2, D3, D4 | In progress | Dec 16 2:09 PM. Three multi-select controls each scoped to six D2 sheets per §7. Month-to-Month passed. Internet and Age live tests pending. |
| W-35 | At least one filter or highlight action connecting multiple visualizations | Word §9 | Same actions as C-30 | Plan section 7 | Met | D1 saved Contract filter targets heatmap only. Month-to-Month selection verified with four cells and stable KPIs and donut. Auto-clear configured, live reset pending. D2 category highlight targets only Top Reasons. Competitor selection verified. |
| W-36 | Informative customized tooltips | Word §9 | Same as C-32 | All analysis sheets | Planned | Not built |
| W-37 | Consistent colors, fonts, labels, and formatting | Word §9 | Section 5 layout acceptance check, 0–100% rate bars, N = 5 through 20 | All dashboards | Planned | Not built |
| W-38 | Layout that is easy to navigate and interpret | Word §9 | Four pages, tiled layout, navigation row, one question per chart | All dashboards | Planned | Not built |
| W-39 | At least five meaningful findings supported by visualizations | Word §9 | F1 through F5 in plan section 1, each tied to named sheets | Insight boxes and those sheets | Planned | Findings computed in Python. Not yet supported by a Tableau view |
| W-40 | At least three actionable recommendations | Word §9 | Recommendations 1–3 in plan section 1 | Insight boxes | Planned | Written in the plan. Not placed in Tableau |
| W-41 | Packaged `.twbx` with worksheets, dashboards, and the data needed to open them | Word, Deliverables | Export steps in plan section 8.H | `Santiago_Jesus_CECS450_FinalProject.twbx` | Planned | File does not exist |
| W-42 | Project summary of the approach, findings, and recommendations | Word, Deliverables | Combined with C-38 so one page satisfies both | Summary document | Planned | Not written |
| W-43 | Final presentation demonstrating the dashboard, the interactions, and the findings | Word, Deliverables | Five-minute live path in plan section 8.G. No slide deck unless the instructor asks | Live demo | Planned | Not rehearsed |
| W-44 | Encouraged, not required: parameters, LOD expressions, dynamic titles, further calculated fields, more actions | Word, General Expectations | Top N parameter, `Overall Churn Rate` FIXED LOD, dynamic city titles, extra calculations, four actions | Plan sections 4 and 7 | Planned | Not built |

## Project decisions that are not instructor requirements

These rows keep later edits from treating a design choice as a graded mandate.

| ID | Decision | Source | Where it lives | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| P-01 | Four dashboards rather than three | Plan, agreed in `AGENTS.md` | Page 4 | Planned | Decision recorded. Workbook not built |
| P-02 | Churn-rate denominator includes Joined customers | Canvas example formula and `AGENTS.md` | `Churn Rate` | Planned | Both rates computed. 26.54% is the displayed definition |
| P-03 | Tenure bands 1–3, 4–12, 13–24, 25–48, 49–72 | Plan. Canvas requires a tenure group and does not define the cuts | `Tenure Group` | Met | Manual sorting confirmed by Jesus. Dec 15 ZZ Group Validation matched all 20 CSV cells. Cuts cover tenure 1 through 72 with no overlaps. Counts sum to 7,043 |
| P-04 | Age bands Under 30, 30–44, 45–59, 60+ | Canvas example | `Age Group` | Met | Manual sorting confirmed by Jesus. Dec 15 ZZ Group Validation matched all 20 CSV cells. Counts 1,401 / 1,943 / 1,917 / 1,782 |
| P-05 | Do not chart Offer or referrals | Plan, after the profile showed tenure confounding and no clear action | Omitted on purpose | Verified (data only) | Offer tenure bands and referral rates are in plan section 2 |
| P-06 | Phone, streaming, backup, and device protection are documented and not given their own charts | Plan, to keep page 4 inside the design system while meeting the three-view service minimum | Analysis in the plan; security tooltip may mention them | Verified (data only) | Rates in plan section 2 |
| P-07 | Original CSVs and `AGENTS.md` stay unchanged | Project instruction for this planning pass | — | Met | This pass created only `PROJECT_PLAN.md`, `PROGRESS.md`, and `VALIDATION.md` |

`P-07` concerns the planning pass only. It records a planning constraint, not a graded Tableau requirement.

## Implementation checks

These are tests for existing rows. Keep them pending until Jesus confirms the live results.

| Rows | Check | Live evidence |
| --- | --- | --- |
| C-02, C-03, R-01 | Customers Many → ZIP Population One, Some records match, both keys strings, dictionary separate | Confirmed in both Dec 15 screenshots |
| W-05, W-12, W-26 | ZZ Validation, COUNT and COUNTD 7,043, churned 1,869, rate 26.54%, revenue $21,371,131.69 | Dec 15 screenshot confirms 1,869 and 26.54%. Revenue displayed as 21,371,132. COUNT and COUNTD both 7,043 confirmed. Los Angeles revenue shows cents correctly. Full revenue confirmed at $21,371,131.69 after reset. |
| C-27 | 1,626 served ZIPs, population 33,556,890. All ZIPs including 45 unused give 33,881,838. Los Angeles alone gives 2,314,223. Restore All. | Dec 15 screenshot confirms 33,556,890. Dec 15 Los Angeles screenshot matches 293 IDs and distinct IDs, 78 churned, 26.62%, 2,314,223 residents and $852,725.23. Full view restored at 7:38 PM. |
| C-11 | Check full and filtered totals above. Category highlight preserves shares. | Baseline and Month-to-Month passed. Competitor highlight preserved shares Dec 16 2:16 PM. |
| C-28, W-26 | Filter D3 to Los Angeles. D3 revenue $852,725.23 and revenue/customer $2,910.33. D1 stays $21,371,131.69 and $3,034.38. Test each inclusion and exclusion in §7. | Pending |
| C-35, C-36, R-07 | D2 Age chart with month-to-month and fiber shows age 60+ at 438/597 (73.37%) without clipping. Verify overall captions, long labels, navigation and controls at actual size. | Pending |

## Open items before submission

| Item | Why it is still open | What closes it |
| --- | --- | --- |
| Every Tableau row above | ZZ Validation started, dashboard tests pending | Build, then retest each target in plan section 8 and update this matrix |
| Canvas screenshot wording | Transcription could differ from a pixel of the original image | If Jesus opens the screenshots and finds a conflict, the screenshot wins and this matrix gets a note |
| 110 versus 100 points | No conversion rule in the local instructions | Leave the rubric as written |
| Live demo format | Word requires a demonstration and does not name a file | Confirm with the instructor only if class time or a recording is announced. Prepare the live path either way |
| One-page summary length | Draft will overflow if every calculated field is explained in prose | Keep the field list as names, after the workbook is final |
