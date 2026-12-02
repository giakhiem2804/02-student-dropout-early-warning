# Dashboard: Student dropout early warning

**Tool:** Power BI Desktop
**Files:** `STUDENT.pbix` (report), `STUDENT.pdf` (export of all four pages), `screenshots/` (one image per page)
**Data:** one table, `data/risk_scores.csv` (4,424 students, one row each), produced by section 11 of the notebook.

The four pages follow the story of the analysis: what happens → when it first shows → who is at risk → what to do about it.

| Page | For | Title | Question it answers |
|---|---|---|---|
| 1. Outcome Overview | Planning and senior leaders | One in three students does not complete their degree | How many students drop out, graduate late or graduate? |
| 2. First-Semester Indicators | Advisers, course coordinators | First-semester results provide the earliest warning of dropout | What does semester 1 tell us about who will drop out? |
| 3. Student Risk Factors | Student Financial Support, advisers | Overdue tuition fees and mature-age entry are the strongest risk signals | Which financial and personal factors go with dropout? |
| 4. Support Recommendations | Advisers | Early identification enables targeted academic and financial support | Which support do flagged students need, and how far can the risk bands be trusted? |

![Page 1](screenshots/01_outcome_overview.png)
![Page 2](screenshots/02_first_semester_indicators.png)
![Page 3](screenshots/03_student_risk_factors.png)
![Page 4](screenshots/04_support_recommendations.png)

## Preparation

### Import
Set *File → Options → Current File → Regional Settings → Locale for import* to **English (United States)**, otherwise decimals in the CSV are read as thousands.

### Sort-order columns
So that groups sort in a logical order rather than alphabetically. Select the text column → *Column tools → Sort by column*, then hide the order column.

DAX calculated columns:

```DAX
Age group order = SWITCH(risk_scores[Age group], "20 or under", 1, "21-24", 2, "25 and over", 3)
Target order    = SWITCH(risk_scores[Target], "Dropout", 1, "Enrolled", 2, "Graduate", 3)
Sem1 status order =
SWITCH(risk_scores[Sem1 status],
    "Enrolled, no evaluations", 1,
    "Sat exams, passed none", 2,
    "No units enrolled", 3,
    "Passed at least one unit", 4)
```

**Risk band sort** is built in Power Query (*Add Column → Conditional Column*: High = 1, Medium = 2, Low = 3), not in DAX. A DAX version causes a circular dependency, because measures used elsewhere in the model already filter on `risk_band`.

### Label columns
Readable labels for legends, so the original data columns stay unchanged.

```DAX
Fee status = IF(risk_scores[Tuition fees up to date] = "no", "Fees overdue", "Fees paid")

Scholarship status = IF(risk_scores[Scholarship holder] = "yes", "Scholarship", "No scholarship")
```

### Suggested action column (page 4)
Turns the main findings into the support a flagged student is likely to need. A student can need more than one type of support. Gender is deliberately not used (see the ethics note below).

```DAX
Suggested action =
VAR a1 = IF(risk_scores[Sem1 (approved)] = 0 && risk_scores[Sem1 (enrolled)] > 0, "Academic support; ")
VAR a2 = IF(risk_scores[Tuition fees up to date] = "no", "Financial support; ")
VAR a3 = IF(risk_scores[Age group] = "25 and over", "Flexible study options; ")
RETURN IF(a1 & a2 & a3 = "", "Adviser check-in", a1 & a2 & a3)
```

## Measures

Create these with *New measure* (or all at once in DAX query view, then *Update model*), not as calculated columns.

```DAX
Students  = COUNTROWS(risk_scores)
Dropouts  = CALCULATE([Students], risk_scores[Target] = "Dropout")
Enrolled  = CALCULATE([Students], risk_scores[Target] = "Enrolled")
Graduates = CALCULATE([Students], risk_scores[Target] = "Graduate")

Dropout rate    = DIVIDE([Dropouts], [Students])
Enrolled rate   = DIVIDE([Enrolled], [Students])
Graduation rate = DIVIDE([Graduates], [Students])

-- Page 2
Passed none in sem 1 =
CALCULATE([Students], risk_scores[Sem1 (approved)] = 0, risk_scores[Sem1 (enrolled)] > 0)
Dropouts who passed none in sem 1 =
CALCULATE([Dropouts], risk_scores[Sem1 (approved)] = 0, risk_scores[Sem1 (enrolled)] > 0)
Share of dropouts who passed none = DIVIDE([Dropouts who passed none in sem 1], [Dropouts])

-- Page 3
Dropout rate (fees overdue) = CALCULATE([Dropout rate], risk_scores[Tuition fees up to date] = "no")
Dropout rate (fees paid)    = CALCULATE([Dropout rate], risk_scores[Tuition fees up to date] = "yes")
% of students with fees overdue =
DIVIDE(CALCULATE([Students], risk_scores[Tuition fees up to date] = "no"), [Students])
% of dropouts with fees overdue =
DIVIDE(CALCULATE([Dropouts], risk_scores[Tuition fees up to date] = "no"), [Dropouts])

-- Page 4
High risk students = CALCULATE([Students], risk_scores[risk_band] = "High")
Flagged students   = CALCULATE([Students], risk_scores[risk_band] IN {"High", "Medium"})
Dropout recall (flagged) =
DIVIDE(CALCULATE([Dropouts], risk_scores[risk_band] IN {"High", "Medium"}), [Dropouts])
Precision (High band) =
DIVIDE(CALCULATE([Dropouts], risk_scores[risk_band] = "High"), [High risk students])
Graduates flagged % =
DIVIDE(CALCULATE([Graduates], risk_scores[risk_band] IN {"High", "Medium"}), [Graduates])

Need academic support  = CALCULATE([Flagged students], CONTAINSSTRING(risk_scores[Suggested action], "Academic"))
Need financial support = CALCULATE([Flagged students], CONTAINSSTRING(risk_scores[Suggested action], "Financial"))
Need flexible study    = CALCULATE([Flagged students], CONTAINSSTRING(risk_scores[Suggested action], "Flexible"))
Need adviser check-in  = CALCULATE([Flagged students], risk_scores[Suggested action] = "Adviser check-in")
```

Format rates as a percentage with 1 decimal place and counts with a thousands separator.

## Colour rules
Each category keeps the same colour on every page.

| Category | Colour |
|---|---|
| Outcome: Dropout / Enrolled / Graduate | red / mint / light blue |
| Single-measure bars (dropout rate) | red |
| Risk group vs comparison group (e.g. Fees overdue vs Fees paid) | red vs grey |
| Scholarship: No scholarship / Scholarship | orange / blue |
| Risk band: High / Medium / Low | red / orange / grey |
| Gender | two neutral colours (not blue/pink) |

Charts use an insight-style title (what the chart shows) and a short subtitle (what is plotted).

## Page 1. Outcome Overview
- **Cards:** Total Students, Dropout rate, Enrolled rate, Graduation rate.
- **Bar chart:** Dropout rate by Course, sorted high to low. Title *Dropout rate varies widely across courses*, subtitle *Differences reflect student mix, not the course itself*. The analysis showed course differences come from who enrols (mature students, low semester-1 pass rates), not from the course as such. Biofuel Production Technologies has only 12 students.
- **100% stacked column:** Target by Daytime/evening attendance. Title *Outcome by attendance mode*.
- **Slicers:** Gender, Age group.

## Page 2. First-Semester Indicators
- **Cards:** Students who passed no units in sem 1 (538), Dropouts who passed none in sem 1 (493), Share of dropouts who passed none (34.7%).
- **Bar chart:** Dropout rate by Sem1 status. Title *Passing no units in semester 1 means near-certain dropout*, subtitle *Dropout rate by Semester 1 status*.
- **Clustered column:** Students by Sem1 (approved), legend Target, filtered to 12 units or fewer, categorical axis. Title *Units passed in semester 1: dropouts peak at zero*, subtitle *Number of students by units passed in semester 1 and final outcome*. Dropouts peak at 0 units passed (570); graduates peak at 6 (916).
- **Slicers:** Age group, Course.

## Page 3. Student Risk Factors
- **Gauges (max 100%):** Dropout rate – fees overdue (86.6%), Dropout rate – fees paid (24.7%), % of students with fees overdue (11.9%), % of dropouts with fees overdue (32.2%). Together they show that a small group (12% of students) accounts for a third of dropouts.
- **Main chart (clustered bar):** Y-axis Age group, X-axis Dropout rate, legend Fee status. Title *Overdue fees raise dropout risk in every age group*, subtitle *Dropout rate by age group and fee status*. Fees overdue 77% / 80% / 95% vs fees paid 17% / 27% / 44%.
- **Supporting chart (clustered bar):** Y-axis Fee status, X-axis Dropout rate, legend Scholarship status. Title *Scholarships cut risk, even with overdue fees*, subtitle *Dropout rate by fee status and scholarship*. Overdue: 89% without vs 61% with a scholarship (only 46 students); paid: 30% vs 10%.
- **Context chart (bar):** Dropout rate by Gender (male 45%, female 25%). Subtitle *Shown for context only; not used as a risk flag*.
- Fee status is a warning sign, not necessarily a cause: the data does not show when it was recorded, so students who had already decided to leave may have stopped paying.
- Displaced (28% vs 38%, explained by age) and Debtor (adds nothing once fee status is known) are covered in the case README, not charted.

### Ethics note on gender
Gender is shown only to understand the student population. It is not used as a risk flag or as a reason to contact a student: flagging students for being male would be discriminatory. The Suggested action column therefore does not use gender. The risk model itself does include gender among its inputs; see the Ethics section of the case README.

## Page 4. Support Recommendations
- **Header:** title, plus the subtitle *Act before semester 2: give academic support to students who pass no units and financial support to those with overdue fees. The model flags 9 in 10 future dropouts.*
- **Cards:** Flagged students (2,341), Dropout recall (flagged) (89.7%).
- **Column chart (main):** Need academic support (538), Need financial support (517), Need flexible study (834), Need adviser check-in (1,063). Title *Support needed among flagged students*, subtitle *Flagged students (High + Medium) by suggested action; a student can need more than one*.
- **100% stacked bar:** risk_band (sorted by Risk band sort) by Target, data labels on. Title *High band: 4 in 5 actually dropped out*, subtitle *Actual outcome by model risk band (out-of-fold scores, all 4,424 students)*.
- **Scatter:** X-axis Sem1 (approved), Y-axis prob_dropout, legend risk_band, details student_id. Title *Fewer units passed in semester 1, higher dropout risk*, subtitle *Each dot is one student, coloured by risk band*.
- A named contact list is not shown on the dashboard; an example is given in the case README.

## Expected values (to check the build)

| Measure | Expected (all students) |
|---|---|
| Students | 4,424 |
| Dropout / Enrolled / Graduation rate | 32.1% / 17.9% / 49.9% |
| Dropout rate: fees overdue vs paid | 86.6% vs 24.7% |
| % of students / % of dropouts with fees overdue | 11.9% / 32.2% |
| Dropout rate: 20 or under / 21-24 / 25 and over | 21.2% / 33.7% / 55.4% |
| Passed none in sem 1 / of whom dropouts | 538 / 493 |
| High risk students / Flagged (High + Medium) | 1,262 / 2,341 |
| Dropout recall (flagged) | 89.7% |
| Precision (High band) | 79.1% |
| Graduates flagged % | 21.7% |
| Need academic / financial / flexible / adviser check-in | 538 / 517 / 834 / 1,063 |

If a number differs, check the import locale first, then the measure filter.
