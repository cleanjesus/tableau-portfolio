# CECS 450 Final Project Plan

Telecom customer churn dashboard for Jesus Santiago. Architecture approved. Manual implementation starts with section 10. Tableau results await confirmation.

**Due:** Wednesday, December 16, 2026, 7:00 PM, as transcribed from the Canvas screenshots.  
**Submission files:** `Santiago_Jesus_CECS450_FinalProject.twbx` and a separate written summary of one page at most.  
**Working rule:** Canvas defines the three required dashboards, the named visuals, the interactions, and the rubric. The Word guidelines add analytical minimums. Satisfy both. The fourth dashboard is a project decision that keeps those minimums from crowding the required pages.

This file is the build specification. `VALIDATION.md` tracks each requirement. `PROGRESS.md` is the handoff for the next work session. `AGENTS.md` remains the short orientation and was not edited.

The five Canvas screenshots live in a ChatGPT library this workspace cannot open. Requirements below were checked against `instructions/Canvas.md` and against the Word document text extracted from `instructions/Final Project Guidelines.docx`. The `.docx` text matches `instructions/Guidelines.txt`. If a screenshot and the transcription ever disagree, the screenshot wins.

---

## 1. What to build

A four-page Tableau workbook for a telecom retention team. The viewer should be able to answer:

- Who has already left, and which current customers are in the highest-risk segment?
- What reasons do churned customers give?
- Where is churn concentrated?
- Which services, contracts, and bill characteristics move with churn and with revenue?
- What should the team test first?

The dictionary describes a quarter-end snapshot without identifying the quarter or year. There is no order date and no churn date. Every tenure chart is a snapshot by months with the company, not a calendar time series. Revenue on a churned customer is money already collected, not a forecast of future loss.

### The four dashboards

| # | Dashboard name | Purpose | Audience | Why this page exists |
| --- | --- | --- | --- | --- |
| 1 | Executive Summary | Show the size of the base, the churn rate, and the contract × internet hotspot | Retention lead, in the first minute | Canvas Dashboard 1 |
| 2 | Churn Analysis | Show stated reasons and churn rates across the five required segments | Retention analyst | Canvas Dashboard 2. Highest rubric weight (20) |
| 3 | Revenue and Geography | Show where customers, revenue, and churn sit in California, plus value and bill shape | Retention lead and regional manager | Canvas Dashboard 3 |
| 4 | Customers and Services | Cover demographic, service, billing, and revenue-component views the first three pages cannot hold without clutter | Analyst who is asked “who” and “which add-on” | Project decision. Canvas allows more than three pages. Word requires three demographic views, three service views, three billing views, and a revenue-component analysis |

A three-page workbook would either drop Word minimums or stack more than ten charts on the map page. Four pages is the tighter design. Do not add a fifth.

### Story the pages tell, in order

1. Month-to-month fiber is where churn is concentrated, and 775 of those customers are still active.
2. Customers who left mostly name a competitor’s devices or offer, or a support interaction. Few name the sticker price.
3. San Diego is a local competitive problem on top of that statewide pattern.
4. Households with dependents and customers who subscribe to security or premium tech support churn less. Gender does not separate churn. Those service gaps are associations, partly mixed with tenure, and are a test, not proof that the add-on causes retention.

### Five chart-supported findings

Use these five in the workbook. The one-page summary uses the first three and recommendation 1, with the San Diego review named inside that recommendation.

| ID | Finding | Where it is visible |
| --- | --- | --- |
| F1 | Month-to-month churn is 45.8% (1,655 of 3,610), versus 10.7% on one-year and 2.5% on two-year contracts. Month-to-month fiber is 58.8% (1,107 of 1,882): 26.7% of customers and 59.2% of churners. Fiber also produces 58.1% of revenue ($12.41 million). | D1 contract bar and heatmap |
| F2 | Of 1,869 churners, 45.0% (841) cite a competitor. The top reasons are better devices (313) and a better offer (311). “Price too high” is 78 customers (4.2%). The Attitude category is 314 customers. | D2 category bar and reason lollipop |
| F3 | San Diego churns at 64.9% (185 of 285). Los Angeles, a similar-sized city, churns at 26.6% (78 of 293). San Diego holds 146 of 311 “Competitor made better offer” reasons (46.9%) and only 4.0% of customers. Contract mix implies about a 34.5% San Diego rate; the actual rate is 64.9%. Month-to-month churn in San Diego is 82% (164 of 200), versus about 44% for month-to-month customers elsewhere. Removing San Diego, month-to-month fiber is still 56.6% (995 of 1,758). | D3 map and top-city churn bar |
| F4 | Churn is 38.8% at 4–12 months (440 of 1,135) and 9.5% at 49–72 months (213 of 2,239). Customers with 49–72 months of tenure hold 64.6% of revenue. The 1–3 month band shows 56.8% churn and contains every Joined customer (454) and zero Stayed customers. | D2 tenure chart. Revenue share on D4 tenure chart |
| F5 | Among internet customers, online security subscribers churn at 14.6% versus 41.8% for eligible non-subscribers. Premium tech support is 15.2% versus 41.6%. Inside month-to-month fiber the security gap remains (39.7% of 312 subscribers versus 62.6% of 1,570 non-subscribers), and those subscribers also have longer tenure. Gender is 26.9% versus 26.2%. | D4 security, tech support, and gender charts |

Supporting observations that are on charts and may be spoken, without replacing the five above:

- Customers 60 and older churn at 35.4% (631 of 1,782). On month-to-month contracts that rate is 66.3% (580 of 875). Show the 35.4% on the age chart. The 66.3% appears when the Contract filter is set to Month-to-Month.
- Customers with one or more dependents churn at 6.5% (106 of 1,627), versus 32.6% with none (1,763 of 5,416).
- Unmarried customers churn at 33.0% (1,200 of 3,641), versus 19.7% for married customers (669 of 3,402). Unmarried customers also have much shorter tenure (mean 23.4 months versus 42.0).
- Median valid monthly charge is $79.65 for churned customers, $66.40 for stayed, and $44.00 for joined.
- Historical revenue from customers who have already churned is $3,684,459.82 (17.2% of revenue). Their mean tenure is 18.0 months, versus 41.0 months for customers who stayed.

### Three recommendations

1. **Put the 775 still-active month-to-month fiber customers on a term-contract offer.** This is the first test. It is aimed at people who are still here. Do not describe the $3.68 million already collected from churned customers as money the offer will recover.
2. **Open a San Diego competitive-offer review before any statewide discount.** Nearly half of all “better offer” reasons sit in that one city. Statewide, only 4.2% of churners said the price was too high, so a blanket price cut is the wrong first spend. Pair the contract offer with a device and plan comparison, and send the 314 attitude reasons to support coaching.
3. **Trial online security and premium tech support on unprotected month-to-month fiber customers, and measure retention after the trial.** The current gap is large and it survives the fiber × month-to-month cut, and it is still mixed with longer tenure. Report it as an association and a test.

Language rule for every title, tooltip, insight box, and the written summary: say “associated with” or “cite.” Do not say a contract, a city, or an add-on “causes” churn.

---

## 2. Verified data profile

Computed from the CSVs with Python and pandas on December 15, 2026. Original files were not modified. Recompute inside Tableau before trusting a chart. The targets in section 8 are the acceptance checks.

### Grain and keys

| Table | Rows × columns | Grain | Key check |
| --- | --- | --- | --- |
| `telecom_customer_churn.csv` | 7,043 × 38 | One row per customer | 7,043 unique `Customer ID` values. Zero duplicate rows |
| `telecom_zipcode_population.csv` | 1,671 × 2 | One row per ZIP | 1,671 unique ZIP codes. Zero nulls. Population from 11 to 105,285. No zero or negative population |
| `telecom_data_dictionary.csv` | 40 field definitions | Documentation | Windows-1252 encoding. Not a fact table |

All 1,626 customer ZIP codes match the population file. Forty-five population ZIP codes (combined population 324,948) have no customers. The population file has no city name, so those 45 ZIP codes cannot be placed on a city map.

`Zip Code` is an integer in both files. Every value is already five digits (90,001 through 96,161). California ZIP codes in this extract do not lose a leading zero. Store the field as a string in Tableau anyway, on both sides of the relationship, so it is not treated as a measure.

Each customer ZIP has one latitude, one longitude, and one city. Latitude runs from 32.56 to 41.96. Longitude runs from −124.30 to −114.19. Negative longitude is correct for California. Two ZIP codes share one longitude value; that is not a defect. There are 1,106 cities. A city can contain many ZIP codes (Los Angeles has 60). A ZIP never contains two cities in this file.

### Customer status

| Status | Customers | Share | Meaning used in this project |
| --- | --- | --- | --- |
| Stayed | 4,720 | 67.0% | Still active, tenure 4 to 72 months |
| Churned | 1,869 | 26.5% | Left. Every one of them has a churn category and a churn reason |
| Joined | 454 | 6.4% | Tenure is only 1, 2, or 3 months. None of them have a churn reason |

**Churn rate used on every KPI and rate chart:** 1,869 / 7,043 = 26.54%, displayed as 26.5%. The denominator is every customer, including Joined. Excluding Joined, the rate is 1,869 / 6,589 = 28.4%. Show 26.5% and state the denominator in the KPI tooltip. Do not put both rates on the dashboard.

`Churn Category` and `Churn Reason` are blank for all 5,174 customers who stayed or joined, and filled for all 1,869 who churned. That blank is “not asked,” not a data hole. Reason charts keep a permanent filter of Customer Status = Churned.

### Fields that look missing and are not

| Field | Blanks | Business meaning | Treatment |
| --- | --- | --- | --- |
| Offer | 3,877 | Dictionary value “None.” The file stores that as blank, not the word None. About half of every status has no offer | Calculated field `Offer (Clean)` = “No Offer”. Do not chart Offer as a churn driver |
| Internet Type and all internet add-ons, plus Avg Monthly GB Download | 1,526 | Exactly the customers with Internet Service = No | Label type as “No Internet”. Leave add-on blanks as null so “No” still means “has internet and declined the add-on” |
| Multiple Lines and Avg Monthly Long Distance Charges | 682 | Exactly the customers with Phone Service = No. None of those rows have long-distance dollars | Same rule. Phone charts use Phone Service = Yes when the question is about multiple lines |
| Churn Category, Churn Reason | 5,174 | Customer did not churn | Filter reason views to Churned. Keep this filter off rate views |

Offers are handed out in tenure bands, so offer churn mostly restates tenure. Offer A is only tenure 66–72 months (520 customers, churn 6.7%). Offer E is only tenure 1–10 months (805 customers, including 175 who joined, churn 52.9%). Do not build an Offer chart and do not add an Offer filter.

### The real data defect

`Monthly Charge` is negative for 120 customers: integers from −1 through −10. Their total charges and total revenue are positive and in a normal range. Implied charge (Total Charges / Tenure in Months) for those 120 rows averages about $63, in line with everyone else. The negative prices are invalid current prices.

| Status | Invalid monthly charges |
| --- | --- |
| Stayed | 84 |
| Churned | 30 |
| Joined | 6 |

Keep all 120 customers in counts and in revenue. Exclude the bad prices from charge statistics with `Valid Monthly Charge`.

| Monthly charge average | Value |
| --- | --- |
| Raw field, all 7,043 rows | $63.60 |
| Valid prices only, 6,923 rows | $64.79 |
| Valid median | $70.35 |

Valid monthly charge has no classical outliers. The interquartile range is $35.50 to $89.90, the upper fence is $171.50, and the maximum valid price is $118.75. Total revenue has a long right tail (maximum $11,979.34; 21 customers sit above the upper fence of about $11,094). That tail is real high-value customers, not a reason to delete rows.

### Revenue identity

For every row, to floating-point noise:

`Total Revenue = Total Charges − Total Refunds + Total Extra Data Charges + Total Long Distance Charges`

The dictionary spells “refunds” and “long distance” wrong in that sentence. The arithmetic in the file is exact. Use the provided `Total Revenue` field. Do not rebuild it for the KPIs.

| Component | Amount | How to talk about it |
| --- | --- | --- |
| Total Revenue | $21,371,131.69 | Company total. Average per customer $3,034.38 |
| Total Charges | $16,060,725.24 | 75.2% of revenue |
| Total Long Distance Charges | $5,275,906.10 | 24.7% of revenue. 6,361 customers, everyone with phone service |
| Total Extra Data Charges | $48,320.00 | 0.2% of revenue. 728 customers |
| Total Refunds | $13,819.65 | 0.09% of total charges. 525 customers. Maximum refund $49.79 |
| Revenue from churned customers | $3,684,459.82 | 17.2% of revenue. Already collected |
| Revenue from stayed customers | $17,632,392.12 | 82.5% |
| Revenue from joined customers | $54,279.75 | 0.3%. Mean tenure 1.7 months |

Two-year contracts produce $9.04 million (42.3% of revenue) at a 2.5% churn rate. Month-to-month produces $6.16 million from many more people, at a 45.8% churn rate.

### Segment rates used in titles and tooltips

Churn rate means churned customers divided by all customers in the segment, including Joined.

| Segment | Customers | Churned | Churn rate | Notes |
| --- | --- | --- | --- | --- |
| Month-to-Month | 3,610 | 1,655 | 45.8% | 51.3% of the base, 88.6% of churners |
| One Year | 1,550 | 166 | 10.7% | |
| Two Year | 1,883 | 48 | 2.5% | |
| Fiber Optic | 3,035 | 1,236 | 40.7% | $12.41 million revenue |
| Cable | 830 | 213 | 25.7% | |
| DSL | 1,652 | 307 | 18.6% | |
| No Internet | 1,526 | 113 | 7.4% | |
| Fiber × Month-to-Month | 1,882 | 1,107 | 58.8% | 775 still active (689 stayed, 86 joined) |
| Bank Withdrawal | 3,909 | 1,329 | 34.0% | Volume problem |
| Credit Card | 2,749 | 398 | 14.5% | |
| Mailed Check | 385 | 142 | 36.9% | Small base, lower bills, shorter tenure |
| Under 30 | 1,401 | 304 | 21.7% | |
| 30–44 | 1,943 | 475 | 24.4% | |
| 45–59 | 1,917 | 459 | 23.9% | |
| 60+ | 1,782 | 631 | 35.4% | |
| 1–3 months | 1,051 | 597 | 56.8% | 454 joined and 0 stayed. Do not quote as “new customers churn at 57%” |
| 4–12 months | 1,135 | 440 | 38.8% | First band that contains stayed customers |
| 13–24 months | 1,024 | 294 | 28.7% | |
| 25–48 months | 1,594 | 325 | 20.4% | |
| 49–72 months | 2,239 | 213 | 9.5% | 64.6% of revenue |
| No dependents | 5,416 | 1,763 | 32.6% | Dependents of 4 or more are only 26 people. Do not plot those counts separately |
| 1 or more dependents | 1,627 | 106 | 6.5% | |
| Female | 3,488 | 939 | 26.9% | |
| Male | 3,555 | 930 | 26.2% | |
| Paperless Yes | 4,171 | 1,400 | 33.6% | Mean valid monthly charge is also higher ($73.60 versus $51.96) |
| Paperless No | 2,872 | 469 | 16.3% | |

Internet-only add-on rates (5,517 customers with Internet Service = Yes, base churn 31.8%):

| Add-on | Subscribed churn | Not subscribed churn | Also true |
| --- | --- | --- | --- |
| Online Security | 14.6% (of 2,019) | 41.8% (of 3,498) | Mean tenure 45 versus 26 months |
| Premium Tech Support | 15.2% (of 2,044) | 41.6% (of 3,473) | Same tenure pattern |
| Online Backup | 21.5% | 39.9% | Weaker than security. Mention in the security tooltip, no separate chart |
| Device Protection Plan | 22.5% | 39.1% | Same |
| Streaming TV, Movies, Music | About 3 to 5 percentage points lower for subscribers | | Subscribers pay more. No separate chart |
| Unlimited Data | 31.7% versus 32.9% | | No meaningful gap |

Phone service is 26.7% (has phone) versus 24.9% (no phone). Multiple lines, among phone customers, is 28.6% versus 25.0%. No phone chart. The gap is too small to spend a tile on, and the three service views are internet type, online security, and premium tech support.

### Geography and population

| Check | Result |
| --- | --- |
| Customers per ZIP | Mean 4.3, median 4, maximum 43. 1,280 of 1,626 ZIP codes have fewer than 5 customers |
| Cities with at least 50 customers | 9 |
| Cities with at least 30 customers | 18 |
| Statewide customers per 10,000 residents in served ZIP codes | 7,043 / 33,556,890 × 10,000 = 2.10 |
| Same figure using all 1,671 ZIP codes | 7,043 / 33,881,838 × 10,000 = 2.08 |
| Highest ZIP “penetration” | Malibu ZIP, 5 customers / 11 residents = 45%. A small denominator, not a priority market |
| ZIP codes with penetration above 100% | None |

Summing `Population` after it has been repeated on customer rows produces 155,929,226, which is 4.65 times the population of served ZIP codes. Los Angeles served-ZIP population is **2,314,223**. The same population summed once per Los Angeles customer is **11,318,909**. If a Tableau sheet shows the second number, population is being repeated. Fix that before publishing the map.

San Diego served-ZIP population is 1,145,090 (285 customers). Customer penetration is not the geographic story. Churn rate and the competitor-offer concentration are.

### Other checks that stay off the dashboards

- Referrals: customers with exactly one referral churn higher than customers with zero referrals, including inside month-to-month. Customers with four or more referrals churn at 3.6%. There is no clear operational action, so referrals are not charted.
- No whitespace problems in text fields, no duplicate city names that differ only by case, no duplicate customer IDs.
- Age runs from 19 to 80 (mean 46.5, median 46) with no nulls. Tenure runs from 1 to 72 with no nulls. Total charges run from $18.80 to $8,684.80 with no nulls and no negatives.
- Correlation of tenure with total revenue is 0.85. A histogram of total charges would mostly restate tenure. The scatter and the revenue-by-tenure bar carry that relationship.

---

## 3. Data model

Do this before any dashboard.

Follow section 10 for the exact connection and baseline checks. Relate Customers (Many) to ZIP Population (One) with matching string ZIP keys. Keep Some records match on both sides. The dictionary is a separate reference source. Keep all customers including Joined and all 120 negative charges. Apply cleaning only to charge measures.

### Population formula and scope

Use the population table’s SUM at its own grain through the relationship. On population views, including the D3 map and population KPI, filter Customers → Zip Code to non-null values to restrict the denominator to ZIPs with matching customers. Confirm the total against section 10 before using the ratios in section 4. When segment filters narrow the ZIP set, label the denominator “Residents of ZIPs represented in the selection.” Check the customer ZIP list and population sum after filtering. Never sum repeated population from a flat customer join or use a city-level minimum across several ZIPs. If a total fails, inspect the keys and matching ZIPs before changing formulas.

## 4. Calculated fields

Create these in this order. Formats are part of the field, so every later sheet inherits them.

The Word formula writes churn rate × 100. In Tableau, store the ratio between 0 and 1 and set the default format to **Percentage, 1 decimal**. A second × 100 would display 2654.0%.

Compare COUNT and COUNTD of Customer ID. Both must equal 7,043. COUNTD alone can hide duplicate rows. Verify customer revenue and the sum of Churn Flag independently.

### Required fields

**Churn Flag** — measure, number, 0 decimals.

```tableau
IF [Customer Status] = "Churned" THEN 1 ELSE 0 END
```

`SUM([Churn Flag])` is the number of churned customers. It must equal 1,869 with no filters.

**Churn Rate**

```tableau
SUM([Churn Flag]) / COUNTD([Customer ID])
```

Format: Percentage, 1 decimal. This is the rate for whatever groups and filters are in the view. Joined customers stay in the denominator because they are customers.

**Age Group** — dimension, string.

```tableau
IF ISNULL([Age]) THEN "Unknown"
ELSEIF [Age] < 30 THEN "Under 30"
ELSEIF [Age] < 45 THEN "30-44"
ELSEIF [Age] < 60 THEN "45-59"
ELSE "60+"
END
```

There are no null ages today. The Unknown branch keeps a future null from being labeled 60+. Bands match the Canvas example: under 30, 30–44, 45–59, and 60 or older. Age 30 lands in 30–44. Age 60 lands in 60+.

**Age Group Sort** — discrete number. Sort `Age Group` by this field, ascending.

```tableau
CASE [Age Group]
WHEN "Under 30" THEN 1
WHEN "30-44" THEN 2
WHEN "45-59" THEN 3
WHEN "60+" THEN 4
ELSE 5
END
```

**Tenure Group**

```tableau
IF ISNULL([Tenure in Months]) THEN "Unknown"
ELSEIF [Tenure in Months] <= 3 THEN "1-3 months"
ELSEIF [Tenure in Months] <= 12 THEN "4-12 months"
ELSEIF [Tenure in Months] <= 24 THEN "13-24 months"
ELSEIF [Tenure in Months] <= 48 THEN "25-48 months"
ELSE "49-72 months"
END
```

These bands cover every observed tenure from 1 to 72 and do not overlap. The 1–3 band is separated because that is exactly the Joined window.

**Tenure Group Sort**

```tableau
CASE [Tenure Group]
WHEN "1-3 months" THEN 1
WHEN "4-12 months" THEN 2
WHEN "13-24 months" THEN 3
WHEN "25-48 months" THEN 4
WHEN "49-72 months" THEN 5
ELSE 6
END
```

**Revenue per Customer** — currency, 0 decimals.

```tableau
SUM([Total Revenue]) / COUNTD([Customer ID])
```

**Customer Penetration** — percentage, 2 decimals. Tooltip and audit, not the headline KPI. At state level it reads about 0.02%, which is easy to misread.

```tableau
COUNTD([Customer ID]) / SUM([Population])
```

### Fields the dashboards also need

**Valid Monthly Charge** — currency, 2 decimals. Average and the box plot ignore nulls, so the 120 bad prices drop out of those views and the customers remain everywhere else.

```tableau
IF [Monthly Charge] < 0 THEN NULL ELSE [Monthly Charge] END
```

**Internet Type (Clean)**

```tableau
IF [Internet Service] = "No" THEN "No Internet"
ELSE [Internet Type]
END
```

**Offer (Clean)** — build it so the blank is documented. Do not put it on a dashboard.

```tableau
IF ISNULL([Offer]) THEN "No Offer" ELSE [Offer] END
```

**Dependents Group**

```tableau
IF [Number of Dependents] = 0 THEN "No dependents"
ELSE "1 or more dependents"
END
```

**State** — geographic role State / United States. Detail on the map so a city name cannot be geocoded outside California. With explicit latitude and longitude this is extra safety.

```tableau
"California"
```

**Overall Churn Rate** — the benchmark line. A `FIXED` expression ignores ordinary dimension filters and still responds to context filters. Do not put Contract, City, Internet Type, or Age Group into context. The line then stays at 26.5% while the bars show the filtered segment.

```tableau
{ FIXED : SUM([Churn Flag]) / COUNTD([Customer ID]) }
```

**Historical Churned Revenue** — currency, 0 decimals.

```tableau
SUM(IF [Customer Status] = "Churned" THEN [Total Revenue] END)
```

**Customers per 10,000 Residents** — number, 1 decimal.

```tableau
COUNTD([Customer ID]) / SUM([Population]) * 10000
```

**Reason Share** — percentage, two decimals.

```tableau
COUNTD([Customer ID]) / WINDOW_SUM(COUNTD([Customer ID]))
```

**Show Top 10 Reasons** — boolean table calculation.

```tableau
INDEX() <= 10
```

On D2 Top Reasons apply Churned and the selected segment filters first. Sort reasons descending by COUNTD(Customer ID), with a consistent alphabetical tie break. Use Show Top 10 Reasons = True on Filters. For both share pills and the INDEX filter choose Edit Table Calculation → Specific Dimensions, check Churn Reason and Churn Category together, with no restart. One partition covers all displayed categories. Do not use a dimension Top tab or a reason set to exclude the other reasons. INDEX hides excess marks after the denominator is computed. The category action only highlights. With no matching churners show no results rather than a zero rate.

Check All against 313 / 1,869 for the leading reason and 1,512 / 1,869 (80.90%) across ten reasons. Month-to-Month alone should yield 288 / 1,655 and 1,342 / 1,655. Check counts before rounding.

### Parameter

**Top N Cities** — integer parameter.

- Allowable values: list 5, 10, 15, 20.
- Current value: 10.
- Display format: number, 0 decimals.

On the two city bars use City → Filter → Top → By field → Top N Cities by COUNTD(Customer ID). Keep a company-wide cohort of the largest cities. Contract and Internet Type narrow the measures within that cohort. With no matching customers a city can disappear. Sort the retained bars by their displayed metric. Use Edit Title → Insert → Parameters → Top N Cities inside “Revenue in the top <N> cities by customer count” and “Churn rate in the top <N> cities by customer count.”

### Color calculated field, optional

Not required. If a sheet needs a single highlight color for month-to-month, use a dimension:

```tableau
IF [Contract] = "Month-to-Month" THEN "Month-to-Month" ELSE "Term contract" END
```

Prefer position (the axis) for contract and reserve color for customer status or for churn rate. One color meaning per sheet.

---

## 5. Design system

Portfolio standard, still fast to apply in Tableau. Use **Arial** everywhere. It stays stable when the workbook is opened on another machine. Do not import a custom font.

### Color

| Role | HEX | Use |
| --- | --- | --- |
| Ink | `#1F2933` | Titles, axis labels |
| Secondary text | `#52606D` | KPI captions, insight body |
| Page background | `#F4F6F8` | Dashboard background |
| Card | `#FFFFFF` | KPI cards, chart tiles, insight box |
| Hairline | `#E4E7EB` | Card border, 1 px. Gridlines off, or this color if an axis needs a line |
| Navy | `#1F4E79` | Bar charts, active navigation, zero line |
| Churned | `#C2413B` | Customer Status = Churned only |
| Stayed | `#1F7A4D` | Customer Status = Stayed only |
| Joined | `#2F6FED` | Customer Status = Joined only |
| High churn (map, heatmap) | `#C2413B` | Rates well above 26.5% |
| Near the company rate | `#F4E4C4` | Around 26.5% |
| Low churn | `#1F7A4D` | Rates well below 26.5% |

Status colors are for status and for nothing else. Rate charts that are not about status use navy bars, with the company-rate reference line in ink, dashed. The heatmap and the map use one diverging scale centered at 26.5%: green below the company rate, sand at the company rate, red above it. A ZIP or city with four customers can still be pure red or pure green. Size (customer count) and the tooltip count stop that from being read as a large market.

Set the status palette on `Customer Status` once, as default colors, in this order: Stayed, Churned, Joined.

Do not use Tableau’s automatic rainbow. Do not color the contract bars red, amber, and green. Those hues are already reserved for status and for the rate scale.

### Type scale

| Element | Size | Weight | Color |
| --- | --- | --- | --- |
| Dashboard title | 20 | Bold | `#1F2933` |
| Navigation | 11 | Bold | Navy when current, `#52606D` otherwise |
| KPI value | 22 | Bold | `#1F2933` |
| KPI label | 10 | Regular | `#52606D` |
| Chart title | 12 | Bold | `#1F2933` |
| Axis, tick, legend | 9 | Regular | `#52606D` |
| Insight text | 11 | Regular | `#1F2933` |
| Tooltip | 10 | Regular | Default Tableau tooltip styling is fine if the words are rewritten |

Nothing smaller than 9 pt. Turn off sheet titles that only repeat the dashboard title.

### Number formats

| Measure | Display | Tooltip, when the display is rounded |
| --- | --- | --- |
| Customer counts | `#,##0` | Same |
| Churn rate and shares of churners | `0.0%` | Include the fraction, “1,655 of 3,610” |
| KPI total revenue | `$#,##0.0,," million"` | `$#,##0.00` so $21,371,131.69 is visible |
| Other currency | `$#,##0` | Cents only on the validation sheet |
| Tenure | `0.0` with the axis title “Months” | |
| Customers per 10,000 | `0.0` | |
| Penetration in tooltips | `0.00%` | Plus the raw customer count and population |

### Dashboard frame

- Fixed size, all four pages: **1,500 × 1,000 pixels**.
- Tiled layout. Outer padding 8. Gap between tiles 8. Objects aligned to the same left edge.
- Background `#F4F6F8`. Tiles white.
- Legends only when color is not labeled on the mark. The status donut keeps labels and can hide the legend. The map keeps a small churn-rate legend because color is continuous.
- Bar charts with five or fewer categories: label the rate or the value on the bar, and drop the axis if the labels make it redundant. The five small rate charts on page 2 share a 0 to 100% axis so the eye can compare them. Do not label those five twice; labels on the bars are enough, axes synchronized.
- Reference line on every churn-rate bar: `Overall Churn Rate`, label “Company 26.5%”, dashed `#1F2933`.
- No mark labels on the scatter or the map.

### Navigation

A horizontal text row under the title on every page:

`Executive` · `Churn` · `Revenue & Map` · `Customers`

Use Tableau navigation objects, not external URLs. The current page is navy and not a button. The other three are buttons. Build the buttons after all four dashboards exist and have their final names.

### KPI card

White tile, label on top, value below, no icon. Icons are optional and are the first thing to skip. One caption line only where the definition is easy to get wrong:

- Churn Rate caption: “Churned ÷ all customers, including 454 who joined.”
- Avg Monthly Charge caption: “Excludes 120 invalid negative prices.”
- Historical revenue caption: “Already collected from customers who left.”
- Customers per 10,000 caption: “Residents of ZIPs represented in the selection.”

### Insight box

One white tile at the bottom of each page, full width, three short sentences:

1. What this page shows.
2. The strongest number on the page.
3. The action.

Label every static insight and numerical caption **Overall findings · all customers before filters**. Use the short copy in section 6. Keep worksheet titles neutral or dynamic. Only live marks and tooltips should describe the current selection.

### Wireframes

All pages are 1,500 wide. Heights below are approximate shares of the 1,000-pixel canvas.

**01 Executive Summary**

```text
┌ Title: Telecom retention — executive summary          [Churn] [Revenue & Map] [Customers] ┐
│ [Customers] [Churned] [Churn rate] [Revenue] [Avg monthly] [Avg tenure] [Rev / customer] │
│ ┌ Donut: status ┐ ┌ Bar: churn by contract ┐ ┌ Heatmap: internet type × contract ┐      │
│ └───────────────┘ └────────────────────────┘ └────────────────────────────────────┘      │
│ Insight: month-to-month fiber is 58.8% churn. Start with the 775 customers still active. │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**02 Churn Analysis**

```text
┌ Title: Why customers leave                         [Executive] [Revenue & Map] [Customers] ┐
│ Filters: Contract, Internet Type, Age Group                                                              │
│ ┌ Category: share of churners ┐ ┌ Lollipop: top 10 reasons, share of churners ┐              │
│ └─────────────────────────────┘ └──────────────────────────────────────────────┘              │
│ [Contract] [Payment] [Internet type] [Tenure group] [Age group]   each is churn rate, 0–100%  │
│ Insight: competitor devices and offers, not sticker price. Use 4–12 months, not 1–3.         │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

**03 Revenue and Geography**

```text
┌ Title: Where customers and revenue sit              [Executive] [Churn] [Customers] ┐
│ [Total revenue] [Historical churned revenue] [Rev / customer] [Customers per 10,000]          │
│ Filters: Contract, Internet Type, City          Parameter: Top N cities                       │
│ ┌ Map: city centroids ┐ ┌ Top N revenue ┐ ┌ Top N churn rate ┐                               │
│ │ size = customers    │ └───────────────┘ └──────────────────┘                               │
│ │ color = churn rate  │ ┌ Scatter: charge × tenure ┐ ┌ Box: charge by status ┐              │
│ └─────────────────────┘ └──────────────────────────┘ └────────────────────────┘              │
│ ┌ Revenue by contract ┐ ┌ Churn rate by dependents ┐                                         │
│ Insight: San Diego is 64.9% churn and holds 146 of 311 “better offer” reasons.               │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

**04 Customers and Services**

```text
┌ Title: Households, add-ons, and the revenue mix     [Executive] [Churn] [Revenue & Map] ┐
│ Filters: Contract, Age Group                                                                      │
│ [Age histogram] [Churn by marital status] [Churn by gender]                                      │
│ [Online security, internet only] [Premium tech support, internet only] [Paperless billing]       │
│ [Revenue by tenure group] [Revenue by status] [Revenue components]                               │
│ Insight: security and tech support are associated with lower churn. Gender is not.               │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Layout acceptance check

At 1,500 × 1,000 reserve 80 px for the header and navigation, 56 for controls, 96 for insights and 48 for outer spacing and gaps. D3 uses the remaining 720 px for a 90 px KPI row, a 420 px middle section and a 210 px bottom row. Keep the map on the left. Stack the two city lists above the scatter and box plot on the right. Allow vertical scrolling within city lists at N = 15 or 20 rather than compressing labels. Keep headers visible. D4 uses three equal rows of three charts. Give D2 reasons more width than categories and allow wrapping for reason names. Keep padding within tiles.

In presentation mode and after reopening the package, test the longest labels, currency values, All and narrow filters, navigation, insight text, and N = 5, 10, 15, 20. Check the actual display for clipping or unreadable text. If needed raise all pages to 1,100 px high and redistribute space. Preserve all required visuals. Readability is pending a live test.

## 6. Worksheet specifications

Build one KPI sheet and duplicate it. Build one horizontal churn-rate bar and duplicate it. Rename every copy immediately.

Shared churn-rate bar, before duplicating:

- Columns: `Churn Rate`
- Rows: the segment dimension
- Label: `Churn Rate` and `COUNTD([Customer ID])`
- Detail / tooltip: `SUM([Churn Flag])`
- Reference line: `Overall Churn Rate`
- Axis: 0 to 1.00, title hidden if the dashboard section already says “Churn rate”
- Sort: the segment’s sort field, or descending rate when the question is a ranking
- Color: navy `#1F4E79`
- Filter scope: this sheet’s own dimension is not filtered by the quick filter of that same dimension

Tooltip skeleton for rate bars:

```text
<Segment>: <Churn Rate>
<SUM(Churn Flag)> churned out of <COUNTD(Customer ID)> customers
Company churn rate: <Overall Churn Rate>
Rate = churned customers ÷ all customers in this segment, including customers who joined this quarter.
```

### Dashboard 1 — Executive Summary

Business question: How big is the base, how fast is it leaving, and where should retention look first?

| Worksheet | Chart | Shelves | Question it answers |
| --- | --- | --- | --- |
| `KPI Customers` | BAN | `COUNTD([Customer ID])` | How many customers are in the snapshot? Target 7,043 |
| `KPI Churned` | BAN | `SUM([Churn Flag])` | How many have left? Target 1,869 |
| `KPI Churn Rate` | BAN | `Churn Rate` | What share has left, using all customers as the denominator? |
| `KPI Total Revenue` | BAN | `SUM([Total Revenue])` | What has the company collected? |
| `KPI Avg Monthly Charge` | BAN | `AVG([Valid Monthly Charge])` | What does a typical current bill look like, ignoring 120 bad prices? Target about $64.79 |
| `KPI Avg Tenure` | BAN | `AVG([Tenure in Months])` | How long has the average customer been here? Target about 32.4 months |
| `KPI Revenue per Customer` | BAN | `Revenue per Customer` | What is collected revenue per customer? Target about $3,034 |
| `D1 Status Mix` | Donut | Pie: color `Customer Status`, angle `COUNTD([Customer ID])`. Labels: status, count, percent of total | How is the base split among stayed, churned, and joined? |
| `D1 Churn by Contract` | Horizontal bar | Rows `Contract`, columns `Churn Rate`. Sort: Month-to-Month, One Year, Two Year manually | Which contract term leaves at the highest rate? |
| `D1 Internet by Contract` | Highlight table | Rows `Internet Type (Clean)`, columns `Contract`, text and color `Churn Rate`. Tooltip adds customer count and churned count | Where do contract and internet type combine? The fiber × month-to-month cell is the hotspot |

Donut steps: build the pie, add a second mark with a calculated `Donut Hole = 0` as a white circle on a dual axis, hide the axes, and match the hole to the card background. If the dual axis fights you, a labeled pie is worse for the rubric than a donut, so spend the extra minutes. This is the only pie or donut in the workbook.

Highlight-table sort for internet type, top to bottom: Fiber Optic, Cable, DSL, No Internet. Contract left to right: Month-to-Month, One Year, Two Year. Center the percentage. Color on the diverging rate palette, centered at 26.5%. Every cell has at least 191 customers, so this table does not have a small-sample problem. The tooltip still shows the count.

D1 filters: none on the KPIs or the donut, so the headline never changes by accident. The contract bar has a filter action onto the heatmap only (section 7).

**D1 insight copy** — Overall findings · all customers before filters

Contract and internet type identify a retention opportunity. Month-to-month fiber churn was 58.8% (1,107 of 1,882). Test a term offer with the 775 remaining customers.

### Dashboard 2 — Churn Analysis

Business question: Why do customers say they leave, and which groups leave at the highest rates?

| Worksheet | Chart | Shelves and filters | Question it answers |
| --- | --- | --- | --- |
| `D2 Churn Category` | Horizontal bar | Filter Customer Status = Churned. Rows `Churn Category`. Columns: percent of total of `COUNTD([Customer ID])`. Sort descending. Also tooltip the count | Which broad reason groups do leavers name? |
| `D2 Top Reasons` | Lollipop | Churned only. Rows Churn Reason. Columns Reason Share twice. Churn Category on Detail. Apply the late INDEX filter and addressing in section 4. | Which reasons account for the largest shares of all selected churners? |
| `D2 Churn by Contract` | Rate bar | Rows `Contract`. Separate sheet from D1 so filters do not bleed | Canvas requires contract again on this page, next to the other rates |
| `D2 Churn by Payment` | Rate bar | Rows `Payment Method`. Sort descending rate. Tooltip must show the mailed-check base of 385 | Which payment method is associated with higher churn, and is the base large enough to matter? |
| `D2 Churn by Internet` | Rate bar | Rows `Internet Type (Clean)` | Which connection type is associated with higher churn? |
| `D2 Churn by Tenure` | Rate bar | Rows `Tenure Group`, sorted by Tenure Group Sort | How does churn change as tenure increases? |
| `D2 Churn by Age` | Rate bar | Rows `Age Group`, sorted by Age Group Sort | Which age band has the highest churn rate? |

Synchronize the dual axes for a thin bar and larger circle. Hide one axis. Use “Top churn reasons · up to 10” and “Share of selected churners.” Show counts and share in tooltips. Avoid fixed coverage percentages in the interactive title.

Tenure caption — “Overall, the first three months include 454 Joined and no Stayed customers. This snapshot does not estimate three-month attrition.”

Show Contract, Internet Type and Age Group. Follow section 7 for exact scope.

**D2 insight copy** — Overall findings · all customers before filters

Competitor devices and offers led the reasons for leaving. Churn was 38.8% at 4–12 months versus 9.5% at 49–72 months. Test a device comparison early in tenure.

### Dashboard 3 — Revenue and Geography

Business question: Where are customers and revenue, what do their bills look like, and which places deserve a local response?

| Worksheet | Chart | Shelves | Question it answers |
| --- | --- | --- | --- |
| `D3 KPI Total Revenue` | Duplicate the D1 worksheet | SUM([Total Revenue]) | Revenue for the D3 selection |
| `D3 KPI Revenue per Customer` | Duplicate the D1 worksheet | Revenue per Customer | Revenue per selected customer |
| `KPI Churned Revenue` | BAN | `Historical Churned Revenue` | How much was already collected from customers who later left? |
| `KPI Customers per 10k` | BAN | `Customers per 10,000 Residents` | How thin is this customer file relative to the people who live in its ZIP codes? Target about 2.1 |
| `D3 Customer Map` | Symbol map | Columns `AVG(Longitude)`, rows `AVG(Latitude)`, detail `City` and `State`, size `COUNTD([Customer ID])`, color `Churn Rate` on the diverging palette | Where are customers, and which cities churn above the company rate? |
| `D3 Revenue by City` | Horizontal bar | Rows `City`. Columns `SUM([Total Revenue])`. Filter: Top N Cities by customer count. Sort by revenue descending. Dynamic title | Which of the largest cities produce the most revenue? |
| `D3 Churn by City` | Horizontal bar | Same Top N filter. Columns `Churn Rate`. Sort by churn rate descending. Dynamic title. Reference line at 26.5% | Among cities large enough to judge, where is the rate actually high? |
| `D3 Charge vs Tenure` | Scatter | Columns `Tenure in Months`, rows `Valid Monthly Charge`, detail `Customer ID`, color `Customer Status`, opacity 20%. One mark per customer | Do churned customers sit toward higher bills and shorter tenure? |
| `D3 Charge by Status` | Box plot | Columns `Customer Status`, rows `Valid Monthly Charge`, detail `Customer ID` so each customer is a row in the box | How does the bill distribution differ for churned, stayed, and joined customers? This is also the outlier view |
| `D3 Revenue by Contract` | Horizontal bar | Rows `Contract`, columns `SUM([Total Revenue])`. Label the dollars. Color navy | Which contract term has produced the most collected revenue? |
| `D3 Churn by Dependents` | Rate bar | Rows `Dependents Group`, columns `Churn Rate` | Which household group is associated with higher churn? Canvas demographic view for this page |

Map tooltip, in this order: city, customers, churned, churn rate, total revenue, number of ZIP codes, population of those ZIP codes, customer penetration, customers per 10,000. Last line of the tooltip: “Penetration uses each ZIP code’s population once. Rates above a few percent show up only where the ZIP population is very small.”

Map interaction: no city labels, because 1,106 names will collide. The bar charts carry the names. Light background map, washout about 50%, no satellite.

If Tableau plots a city in the wrong state, the latitude and longitude shelves are missing and Tableau is geocoding the name. Fix the shelves. Do not hand-correct city locations.

Scatter tooltip: customer ID, status, tenure, valid monthly charge, contract, internet type. Add a trend line only if it draws in a few seconds and does not hide the points. The chart is readable without it: joined customers stack at tenure 1–3, churned customers thin out after long tenure, and churned medians sit at a higher bill.

Box-plot caption — “Overall, 120 negative charges were excluded from charge statistics.” Display current medians in tooltips.

**D3 insight copy** — Overall findings · all customers before filters

The map shows churn of 64.9% in San Diego versus 26.6% in Los Angeles. Review local competitor offers before funding a statewide discount.

### Dashboard 4 — Customers and Services

Business question: Which household traits and add-ons are associated with staying, and what is the revenue actually made of?

| Worksheet | Chart | Shelves and fixed filters | Question it answers | Word area |
| --- | --- | --- | --- | --- |
| `D4 Age Distribution` | Histogram, bin size 5 | Columns `Age` bin, rows `COUNTD([Customer ID])`. Age runs 19 to 80 | How is age spread across the base? | EDA and demographics |
| `D4 Churn by Marital` | Rate bar | Rows `Married` | Are unmarried customers more likely to have churned? | Demographics |
| `D4 Churn by Gender` | Rate bar | Rows `Gender`. Use a neutral title | Does gender separate churn? It does not, at 26.9% and 26.2% | Demographics |
| `D4 Churn by Security` | Rate bar | Fixed filter Internet Service = Yes. Rows `Online Security` | Among people who can buy online security, how do subscribers and non-subscribers differ? | Service usage |
| `D4 Churn by Tech Support` | Rate bar | Same internet-only filter. Rows `Premium Tech Support` | Same question for premium tech support | Service usage |
| `D4 Churn by Paperless` | Rate bar | Rows `Paperless Billing`. Tooltip includes `AVG([Valid Monthly Charge])` | Is paperless billing associated with higher churn, and are those bills also higher? | Billing |
| `D4 Revenue by Tenure` | Bar | Rows `Tenure Group` sorted, columns `SUM([Total Revenue])` | Where does collected revenue sit across the customer life, given that there is no date field? | Revenue, and the stand-in for a time series |
| `D4 Revenue by Status` | Bar | Rows `Customer Status`, columns `SUM([Total Revenue])` | How much of collected revenue sits with customers who have left? | Revenue |
| `D4 Revenue Components` | Horizontal bar | Rows: a dimension built with `Measure Names` limited to Total Charges, Total Long Distance Charges, Total Extra Data Charges, and Total Refunds. Columns `Measure Values` | How large are charges, long-distance charges, extra data, and refunds? | Revenue |

Show customer count and average tenure in service tooltips. Caption both service sheets “Internet customers only.” Use neutral titles “Churn by gender,” “Churn by paperless billing” and “Revenue components.” Show refunds as a deduction. Use Contract and Age Group with the scope in section 7.

**D4 insight copy** — Overall findings · all customers before filters

Among internet customers, churn was 14.6% with security and 41.8% without it. Subscribers also had longer tenure. Test a security and support trial before assuming a retention benefit.

### How the Word minimums are covered without extra charts

| Word area | The three (or more) views |
| --- | --- |
| EDA, at least 3 | Age histogram (distribution), box plot (distribution and outliers), scatter (relationship). Contract, gender, and marital bars cover categorical exploration |
| Churn | Donut (status), category bar and reason lollipop, churn-rate KPI, plus contract, payment, internet, tenure, and age |
| Geography | City map, city filter, city churn bar, city revenue bar. Size = customers, color = churn rate. Latitude and longitude draw the marks |
| Demographics, at least 3 | Age histogram, churn by age, churn by marital status, churn by gender, churn by dependents |
| Service usage, at least 3 | Churn by internet type, churn by online security, churn by premium tech support |
| Billing, at least 3 | Churn by contract, churn by payment method, box plot of monthly charge by status, churn by paperless billing, scatter of charge versus tenure |
| Revenue, at least 2, plus KPIs | Revenue by contract, revenue by tenure, revenue by status, revenue components, and the revenue KPIs |
| Design and storytelling | Seven KPIs on page 1, four more placements on page 3, four filters, one parameter, filter and highlight actions, tooltips, five findings, three recommendations |

Billing comparisons use the D3 scatter and box plot and the D4 paperless chart. Section 7 defines the controls for each.

---

## 7. Interactions

### Quick filters

Use Apply to Worksheets → Selected Worksheets. Set independent page controls, default All, with no context filters. Use single-select Contract and searchable City. A control affects only the targets listed below. D1 and ZZ Validation are excluded from all quick filters.

| Page | Control | Targets |
| --- | --- | --- |
| D2 | Contract | All D2 sheets except Churn by Contract |
| D2 | Internet Type (Clean) | All D2 sheets except Churn by Internet |
| D2 | Age Group | All D2 sheets except Churn by Age |
| D3 | Contract and Internet Type (Clean) | All D3 sheets including the four D3-only KPI sheets and both city bars |
| D3 | City | All D3 sheets except both city bars, which keep their comparison cohort |
| D4 | Contract | All nine D4 sheets including the histogram |
| D4 | Age Group | All D4 sheets except the histogram |

Keep Churned only on category and reason sheets, and Internet Service = Yes only on the two D4 add-on sheets. No status quick filter. Each D2 segment comparison ignores its own control and responds to the other two. D4 has no Internet Type control.

### Parameter and dynamic title

Use the two distinct metric titles in section 4. Keep the Top N selection company-wide. Test all four allowed values and restore 10.

### Actions

| Action | Source | Target | On clear |
| --- | --- | --- | --- |
| Filter | `D1 Churn by Contract` | `D1 Internet by Contract` only | Show all contracts again |
| Highlight | `D2 Churn Category` | `D2 Top Reasons`, on `Churn Category` | Remove the highlight |
| Highlight | `D3 Customer Map` | `D3 Revenue by City` and `D3 Churn by City`, on `City` | Remove the highlight |
| Filter | `D3 Customer Map` | `D3 Charge vs Tenure`, `D3 Charge by Status`, `D3 Revenue by Contract`, `D3 Churn by Dependents` | Show all cities again |

The category highlight only works if `Churn Category` is on the reason sheet (Detail is enough). A reason in another category dims. Clearing the selection restores all ten reasons.

Test every action, then test Clear. Test that a Contract selection on page 2 does not change the page 1 KPIs.

### Tooltips

Rewrite the tooltip on every worksheet in section 6, including each KPI. Delete Tableau’s default field dump. Each tooltip answers “what am I looking at?” in one or two sentences plus the numbers. The map tooltip and the rate-bar skeleton above are the patterns.

### What the viewer can do in the demo

1. On page 1, click Month-to-Month and watch the heatmap isolate that column. Clear it.
2. On page 2, click Competitor and watch the lollipop highlight competitor reasons. Then set Contract to Month-to-Month and show the age bar move, including the 60+ rate rising to 66.3%. Reset to All.
3. On page 3, set Top N to 10, point at San Diego on the churn bar (about 64.9% versus the 26.5% line), and click San Diego on the map so the scatter and the box plot filter to that city. Clear.
4. On page 4, set Contract to Month-to-Month and show that the security gap is still there. Reset to All.

---

## 8. Build order

Do not format fonts and colors until the validation sheet matches. Formatting a wrong total wastes the evening.

### A. Data and validation sheet

1. Complete section 10 first. After confirmation create the remaining calculated fields in section 4 before checking the extended targets below.
2. Build `ZZ Validation` as a text table with these unfiltered values. Read them from the customer side and, for population, from a ZIP view.

| Check | Required value |
| --- | --- |
| `COUNTD([Customer ID])` | 7,043 |
| `SUM([Churn Flag])` | 1,869 |
| Churn Rate | 26.5% (26.54% at two decimals) |
| Stayed / Joined counts | 4,720 / 454 |
| `SUM([Total Revenue])` | 21,371,131.69 |
| `SUM([Total Charges])` | 16,060,725.24 |
| `SUM([Total Refunds])` | 13,819.65 |
| `SUM([Total Extra Data Charges])` | 48,320 |
| `SUM([Total Long Distance Charges])` | 5,275,906.10 |
| `AVG([Valid Monthly Charge])` | about 64.79 |
| `AVG([Monthly Charge])` | about 63.60, proving the raw field is still in the file |
| Null `Valid Monthly Charge` | 120 |
| `AVG([Tenure in Months])` | about 32.39 |
| Revenue per Customer | about 3,034.38 |
| Population at ZIP grain, all served ZIPs | 33,556,890 |
| Population if wrongly summed on customer rows | 155,929,226. This number means stop |
| Los Angeles customers / churned / served population | 293 / 78 / 2,314,223 |
| San Diego customers / churned | 285 / 185 |
| Fiber × Month-to-Month customers / churned | 1,882 / 1,107 |

3. Create a second tiny view, still on `ZZ Validation` or beside it: `Internet Type (Clean)` by `Internet Service`. “No Internet” must line up only with Internet Service = No, 1,526 rows. Churn reason count with the Churned filter must be 1,869, not 7,043.

### B. Calculated fields

Verify the fields created in section 4. Then drop Age Group and Tenure Group one at a time on the validation sheet, then remove them and confirm the counts in section 2: age bands 1,401 / 1,943 / 1,917 / 1,782 and tenure bands 1,051 / 1,135 / 1,024 / 1,594 / 2,239. Those five tenure counts sum to 7,043. The four age counts sum to 7,043.

### C. Worksheets, in dependency order

1. The seven page-1 KPIs. They prove the measures before any chart design.
2. `D1 Status Mix`, `D1 Churn by Contract`, `D1 Internet by Contract`.
3. The shared rate-bar pattern, then `D2 Churn by Contract`, Payment, Internet, Tenure, Age.
4. `D2 Churn Category` and `D2 Top Reasons`.
5. Duplicate both D1 revenue sheets for D3 and rename them as in section 6. Build `KPI Churned Revenue` and `KPI Customers per 10k`.
6. `D3 Customer Map`. Check that every mark is inside California and that Los Angeles is in southern California, not Texas or another Glendale.
7. `D3 Revenue by City` and `D3 Churn by City`, including the parameter and both dynamic titles.
8. `D3 Charge vs Tenure`, `D3 Charge by Status`, `D3 Revenue by Contract`, `D3 Churn by Dependents`.
9. The nine page-4 sheets. Security and tech support are duplicates of the rate bar plus the internet filter.

After each chart, compare one number to section 2 before building the next. The fiber × month-to-month heatmap cell must read 58.8%. The San Diego churn bar must read 64.9% when Top N is 10 or higher.

### D. Dashboards

Assemble in order: Executive Summary, Churn Analysis, Revenue and Geography, Customers and Services. Use the names:

- `01 Executive Summary`
- `02 Churn Analysis`
- `03 Revenue and Geography`
- `04 Customers and Services`

Add navigation after all four names are final. Paste the insight copy. Then add filters using “Apply to worksheets → Selected worksheets,” from the table in section 7. Then the parameter. Then the four actions. Then tooltips. Then the color, type, and padding pass.

Hide field labels that say “Churn Rate” five times on page 2 if the section header already says it. Keep one visible axis scale.

### E. Storytelling pass

Check every overall finding with filters cleared. Then change filters to ensure the fixed label stays visible and chart titles and tooltips still describe the selected marks.

### F. Written summary

One page, separate from the workbook. Suggested name: `Santiago_Jesus_CECS450_FinalProject_Summary.docx` or PDF. Canvas asks for the business question, three findings, one recommendation, the calculated fields, and the interactive features. The Word guidelines also want a brief approach. Use this draft only after the Tableau totals match.

**Business question.** Which current customers should the retention team approach first, and which explanation of churn does the evidence support?

**Approach.** The workbook uses the quarter-end customer snapshot (7,043 customers) related to ZIP population on ZIP code. Churn rate is churned customers divided by all customers, including 454 who joined in the quarter. Blank add-on fields mean the customer does not have that service. One hundred twenty negative monthly charges are excluded from charge statistics and kept in every count and revenue total. There is no churn date, so revenue is shown by tenure instead of by calendar month.

**Findings.** (1) Month-to-month fiber customers churn at 58.8% and are 59.2% of all churners; 775 of them are still active. (2) 45% of churners cite a competitor, while 78 cite a price that is too high. (3) San Diego churns at 64.9% and contains 146 of 311 “better offer” reasons.

**Recommendation.** Test a term offer with the 775 active month-to-month fiber customers, tailoring the San Diego offer to local competitor comparisons.

**Calculated fields.** Copy names from the finished workbook, including sorting, cleanup, Reason Share and Show Top 10 Reasons. Include only fields actually used.

**Interactive features.** Contract, Internet Type, Age Group, and City filters; Top N Cities parameter and dynamic city titles; contract filter action onto the heatmap; category highlight onto reasons; map highlight onto the city bars; map filter onto the scatter, box plot, contract revenue, and dependents chart; navigation among the four dashboards; tooltips on every worksheet.

### G. Presentation

Word requires a demonstration. Canvas does not require a video or a slide deck. Do not build slides unless the instructor asks. A live five-minute path:

1. Page 1: read the churn-rate KPI and the denominator. Point at 45.8% versus 2.5%, then at the 58.8% heatmap cell. Click Month-to-Month.
2. Page 2: top two reasons and the 78 price cases. Show the tenure caption so you do not get asked why 1–3 months looks so high.
3. Page 3: San Diego versus the 26.5% line. Click the city. Mention that $3.68 million is historical. Mention 2.1 customers per 10,000 residents so nobody reads a rural ZIP as a growth market.
4. Page 4: security gap, then one sentence that gender is flat and that the add-on gap is not proof of cause.
5. Close with recommendation 1 and the San Diego review.

Be ready for these questions:

- **Why are Joined customers in the denominator?** Because the assigned formula is churned customers over all customers. They are 454 people with tenure of 1–3 months. Excluding them would show 28.4%. The dashboard states which definition it uses.
- **Why is 1–3 month churn so high?** Every customer in that band who is not Joined has already churned. Stayed customers start at tenure 4. The comparison to use is 4–12 months versus later bands.
- **Did price cause churn?** Seventy-eight of 1,869 churners said the price was too high. The larger stated reasons are competitor devices, competitor offers, and support attitude.
- **Is San Diego just more month-to-month?** Month-to-month is more common there, and that mix would imply about a 34.5% rate. The observed rate is 64.9%, and month-to-month churn inside the city is 82%.
- **Why not use the Canvas population example directly on the customer table?** Summing population on customer rows counts Los Angeles as about 11.3 million residents instead of 2.3 million. The workbook sums each ZIP’s population once.
- **What happened to the negative bills?** They are excluded from averages, the scatter, and the box plot. The customers stay in the file.

### H. Package and submit

1. File → Export Packaged Workbook as `Santiago_Jesus_CECS450_FinalProject.twbx`.
2. Close Tableau. Reopen the `.twbx` from a copy of the file, not from the project folder, and confirm the data still loads.
3. Click every navigation button, every filter’s All value, the parameter, and every action’s clear behavior.
4. Read the four insight boxes at 100% zoom on a laptop. If a label collides, fix the label. Do not add another chart.
5. Submit the `.twbx` and the one-page summary. Keep the raw CSVs in `data/` unchanged.

### If time runs short, cut in this order

The rubric’s heaviest categories are churn depth (20), then calculations, KPIs, advanced charts, and interactivity (15 each).

1. Skip custom icons and any second parameter.
2. Skip a gender *chart title rewrite* only after the chart exists. If the page will not fit, drop `D4 Churn by Gender` first. Age histogram, age churn, marital status, and dependents still satisfy three demographic views.
3. Drop `D4 Churn by Paperless` only after contract, payment, and the box plot exist.
4. Do not drop the map, the two city bars, the scatter, the box plot, the heatmap, the donut, the reason lollipop, any of the five page-2 rate charts, the churn KPI, the population KPI or map tooltip, the filters, the parameter, the dynamic title, or the actions.
5. Do not drop revenue components if you have not shown refunds anywhere else. A three-row table is enough if the bar chart will not fit.

---

## 9. Requirement audit

Checked this plan against Canvas sections “Final Dashboard Requirements,” “Required Interactivity,” “Required Calculated Fields,” “Design Expectations,” “Storytelling Requirement,” “Final Submission,” and “Grading Rubric,” and against Word sections 1 through 9 plus the deliverables list.

| Gap found while auditing | Resolution in this plan |
| --- | --- |
| Word needs three demographic, three service, and three billing views that Canvas never names | Page 4, plus the age, internet, contract, payment, and box-plot views on pages 2 and 3 |
| Canvas penetration example double-counts population if it is joined onto customers | Relationship at ZIP grain, validation target 2,314,223 for Los Angeles, per-10,000 display |
| 120 negative monthly charges are undocumented in the assignment notes | `Valid Monthly Charge`. Customers retained. Caption on the KPI |
| Joined customers make the 1–3 month churn rate look like a behavior rate | Separate tenure band and a visible caption |
| Offer blanks and offer “effects” restate tenure | `Offer (Clean)` documents the blank. No Offer chart |
| High ZIP penetration is a small-population artifact | Headline population number is customers per 10,000. Tooltip states the artifact |
| Reason shares and churn rates use different denominators | Different fields, different axis titles |
| A Customer Status filter would force every rate to 0% or 100% | Status is not a quick filter |
| The same contract sheet on two dashboards would share filters | Two sheets, bar on both, page 1 drives the heatmap |
| No date field, while Word asks for a time view when dates exist | Revenue by tenure group, labeled as tenure because the file is one quarter |
| Rubric rows sum to 110 and the assignment header says 100 | Build every rubric row. Do not invent a rescaling |
| Canvas screenshots were not reopened | Transcription and the Word document were both read. Residual risk is a wording detail on a screenshot |
| Dictionary says internet type “None” and the file stores null | `Internet Type (Clean)` |
| `AGENTS.md` says customer ZIPs match the 1,671 population ZIPs | True for every customer ZIP. It does not say every population ZIP has a customer. Forty-five do not |
| Streaming, phone, backup, and referrals were in the source examples or in the data | Checked in section 2. Left off the pages so the required charts stay readable. Phone and streaming gaps are small. Backup agrees with security at a smaller gap |

Residual risks that a build session still has to test, because they cannot be closed in planning:

- Tableau’s relationship must be confirmed against the Los Angeles population target. Use the section 10 checks to isolate unmatched ZIPs.
- City centroids are the average of customer latitudes and longitudes. A city that spans many ZIP codes will sit at a customer-weighted center. That is good enough for a symbol map.
- The donut and the lollipop take the longest to format. Build them before spending time on page 4 decoration.
- The deadline is the evening after this plan. Section 8’s cut order is the contingency. Do not add a region grouping, a referral model, or a forecast.

Nothing in this plan is marked complete. The workbook does not exist yet.

---

## 10. First milestone in Tableau

1. In Tableau Public or Desktop choose Connect → Text File and open `data/telecom_customer_churn.csv`. On Data Source rename the logical table Customers. Leave it on the top canvas. Set Zip Code to String via the column type icon.
2. Under Connections choose Add → Text File and select `telecom_zipcode_population.csv`. Drag it beside Customers on the logical canvas. Rename it ZIP Population. Set its Zip Code to String as well. If Tableau creates a link first, edit it again after the type changes.
3. Click the relationship line. Match Customers.Zip Code = ZIP Population.Zip Code. In Performance Options explicitly set Customers to Many and ZIP Population to One. Keep Some records match on both sides. The 1,671 population keys are unique. All 1,626 customer ZIPs match, leaving 45 population-only ZIPs. A physical join or union is unnecessary.
4. Verify Customer ID, Customer Status and ZIP codes are strings, Population, Age and Tenure in Months are whole numbers, and charges, refunds, revenue, latitude and longitude are decimals. Assign ZIP Code/Postcode to the customer ZIP and Latitude and Longitude roles to coordinates. Use United States for location if prompted. Add the dictionary separately via Data → New Data Source → Text File, then reselect the customer data source on the worksheet.
5. Rename Sheet 1 to `ZZ Validation`. Create Churn Flag and Churn Rate from section 4. Drag Measure Names to Rows and Measure Values to Text. Remove unwanted measures. Add Customer ID twice to Measure Values with Count and Count (Distinct), SUM(Churn Flag), Churn Rate formatted as a two-decimal percentage, SUM(Total Revenue) and SUM(Population). Use no segment or status filters.
6. Drag the customer-side Zip Code to Filters and exclude Null only. Confirm 7,043 rows and unique IDs, 1,869 churned, 26.54%, $21,371,131.69 and 33,556,890 residents. If unmatched ZIPs remain, explicitly select only the 1,626 customer ZIPs, excluding Null. A population-only total of 33,881,838 includes all 1,671 ZIPs. A total of 155,929,226 indicates repeated ZIP populations. Inspect table relationships before proceeding.
7. Temporarily filter City to Los Angeles. Confirm 293 customers, 78 churned, $852,725.23 and 2,314,223 residents. Remove City and confirm the full baseline returns. Save locally. Wait for Jesus to confirm the Tableau readings before proceeding to section 8.
