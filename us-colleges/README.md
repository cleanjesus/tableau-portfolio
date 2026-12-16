# U.S. Colleges

A dark-theme Tableau dashboard of U.S. colleges from the IPEDS survey: where a school is, who enrolls, how selective it is, and what tuition did from 2010–11 to 2013–14.

## Business question
How do location, admissions, test scores, student mix, and tuition differ across U.S. colleges, and what changes when you pick one school?

## Data
- [`data/W6 IPEDS_data US colleges.xlsx`](data/W6%20IPEDS_data%20US%20colleges.xlsx): 1,534 institution records for 2013, about 1,500 colleges, with location, control, admissions, SAT and ACT scores, enrollment by race and sex, and tuition for 2010–11 through 2013–14.
- Class IPEDS extract. The workbook pivots the enrollment-percent columns so one diversity view can show each group.

## Files
- [`us-colleges.twb`](us-colleges.twb): Tableau workbook. It reads the Excel file in `data/`. If Tableau asks for a missing file, point it at that workbook.

A **University Name** filter drives every sheet. The published view opens on California State University-Long Beach.

| View | What it shows |
|---|---|
| Map | College location |
| Diversity | Enrollment share by race and sex |
| Information | Control, locale, ZIP, highest degree, religious affiliation, and state |
| Stats | Applicants, admissions, admission rate, enrolled students, and enrollment rate |
| Details | SAT and ACT percentile scores |
| Tuition | Tuition and fees from 2010–11 through 2013–14 |

## Live dashboard
[View on Tableau Public](https://public.tableau.com/views/U_SCollegesDashboard/U_S_CollegeDashboard)

[![U.S. College Dashboard](images/dashboard.png)](https://public.tableau.com/views/U_SCollegesDashboard/U_S_CollegeDashboard)

## Key insights
- New York has the most records (122), then Pennsylvania (114) and California (93).
- Colleges admitted 55.6% of 8.80 million applicants. Public colleges admitted 60.1%; private nonprofit colleges admitted 50.1%. About 29.3% of admitted students enrolled.
- California State University-Long Beach, the school selected on the public dashboard, admitted 30.8% of applicants, and 25.2% of those admitted enrolled.
- Median tuition rose from $17,740 in 2010–11 to $20,000 in 2013–14. Tuition increased at 1,438 of 1,473 colleges with both years reported (98%).
- At the average college, about 60% of students are White and 58% are women.
