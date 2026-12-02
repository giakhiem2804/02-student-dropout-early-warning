# Catching Them Early: Student Dropout Early Warning

> **Transparency:** independent portfolio project using public data and a simulated business scenario. Modelled results are illustrative, not verified production outcomes.

## At a glance

| | |
|---|---|
| **Problem** | One in three students drops out, and advisers find out too late to help |
| **Approach** | Python EDA and logistic regression on data available before semester 2; Power BI dashboard |
| **Result** | The model flags 9 in 10 future dropouts after semester 1; 4 in 5 students in the High band did drop out |
| **Top signals** | No units passed in semester 1, overdue tuition fees, entry at age 25 or over |
| **Recommendation** | An end-of-semester-1 risk check that routes each flagged student to academic, financial or flexible-study support |
| **Tools** | Python (pandas, scipy, scikit-learn) · Power BI |
| **Links** | [Dashboard](dashboard/README.md) · [Notebook](Student%20Data.ipynb) · [BRD](docs/01_BRD.md) · [User stories](docs/02_user_stories.md) · [Process maps](docs/03_process_maps.md) |

![Dashboard page 4](dashboard/screenshots/04_support_recommendations.png)

## 1. Business problem
A university loses about one in three students before they complete their degree. Advisers usually learn that a student is struggling only after they fail or leave, which is too late to help.

**Business question:** which students can advisers identify as at risk *before semester 2 starts*, and what kind of support should each of them be offered?

**Stakeholders:** Student Success advisers (who to contact), Student Financial Support (students with fee problems), course coordinators (where dropout is concentrated) and planning and analytics (how reliable the risk list is).

## 2. Data
UCI *Predict Students' Dropout and Academic Success* (CC BY 4.0): 4,424 students at one Portuguese higher-education institution, with enrolment, demographic, financial and semester results. Outcome at the end of the normal course duration:

| Outcome | Students | Share |
|---|---|---|
| Graduate | 2,209 | 49.9% |
| Dropout | 1,421 | 32.1% |
| Enrolled (still studying, graduating late) | 794 | 17.9% |

The data has 36 variables plus the outcome, with no missing values or duplicates; the dataset authors had already handled outliers. All values were checked against the data dictionary and fall within the documented codes and ranges. Most students are young, domestic, daytime students, but a quarter entered at 25 or over.

## 3. Approach
1. **Validate and prepare:** check values against the data dictionary; add readable labels next to coded columns.
2. **Explore:** outcome by student profile, financial status, semester-1 results, age and course (crosstabs with chi-square tests, group comparisons, correlation).
3. **Model:** predict the three outcomes using only information available before semester 2. Data split 80/20 into training and test sets, stratified by outcome. All semester-2 variables are excluded to avoid data leakage: they are not available when the decision is made, and they are highly correlated with semester 1 (units passed r = 0.90), so excluding them costs little. Logistic regression and Random Forest with balanced class weights, compared with 5-fold cross-validation.
4. **Score:** give every student an out-of-fold risk score (the model never scores a student it was trained on) and a risk band: predicted Dropout = **High**, predicted Enrolled = **Medium**, predicted Graduate = **Low**. High and Medium are *flagged* for contact. *Recall* is the share of students who later dropped out that were flagged.
5. **Present:** Power BI dashboard that moves from what happens, to when it first shows, to who is at risk, to what to do.

## 4. Key findings

**1. Semester 1 is the clearest early signal.**
538 students enrolled in units in semester 1 but passed none. 493 of them dropped out: about a third of all dropouts, visible before semester 2 with a very simple rule. Among students who passed at least one unit, grades were similar across outcomes (median 12.0 for dropouts vs 13.0 for graduates). The risk is falling behind on workload, not low ability.

<img src="images/01_semester1_signal.png" width="600" alt="Dropout rate by semester 1 status">

**2. Overdue fees are the strongest financial warning sign.**
87% of students with overdue tuition fees dropped out, compared with 25% of those whose fees were paid. Only 12% of students had overdue fees, yet they make up a third of all dropouts. The gap holds in every age group. Overdue fees may be a symptom of a decision to leave rather than its cause, but they are visible to the institution early, which is what matters for early warning.

<img src="images/02_fees_gauges.png" width="800" alt="Fee status gauges">
<img src="images/02_fees_by_age.png" width="600" alt="Dropout rate by age group and fee status">

**3. Scholarships go with lower risk, even when fees are overdue.**
Among students with overdue fees, 61% of scholarship holders dropped out, compared with 89% of those without one. This is an association: scholarships often go to more committed students, so it does not prove that scholarships prevent dropout.

<img src="images/03_scholarship.png" width="500" alt="Dropout rate by fee status and scholarship">

**4. Mature students are at much higher risk.**
Dropout rises from 21% (aged 20 or under) to 34% (21–24) and 55% (25 and over), most likely reflecting work or family commitments that the data does not capture. Students living away from home seemed to drop out less (28% vs 38%), but the difference disappears within each age group: it was an age effect. The age pattern is visible in the fee chart above: dropout rises with age whether fees are paid or not.

**5. Course differences reflect who enrols, not the course itself.**
Technical courses (Informatics Engineering 54%, Equinculture 55%) show low semester-1 pass rates; evening and agricultural courses enrol mostly mature students; vocational courses with a clear career path (Nursing 15%, Social Service 18%) have the lowest dropout.

<img src="images/05_course.png" width="650" alt="Dropout rate by course">

**6. A simple model flags 9 in 10 future dropouts after semester 1.**
Using only enrolment, financial and semester-1 data, the logistic regression flags 89.7% of students who later dropped out. 79% of students in the High band did drop out. The cost is that 21.7% of eventual graduates are also flagged; for an early-warning list this is acceptable, because a false alarm costs one advising conversation while a missed student may be lost. Logistic regression was chosen over Random Forest because it missed fewer dropouts (26 vs 34 on the test set) and is easier to explain to advisers.

| Risk band | Students | Dropped out | Still enrolled | Graduated |
|---|---|---|---|---|
| High | 1,262 | 79.1% | 11.7% | 9.2% |
| Medium | 1,079 | 25.6% | 40.7% | 33.7% |
| Low | 2,083 | 7.1% | 9.9% | 83.0% |

<img src="images/06_risk_bands.png" width="650" alt="Actual outcome by model risk band">

## 5. Dashboard
Built for the university's student success team: planning leaders, academic advisers, Student Financial Support and course coordinators. The four pages move from what happens, to when it first shows, to who is at risk, to what to do, so each audience can go straight to the page that supports its decision. Design, measures and colour rules are documented in [`dashboard/README.md`](dashboard/README.md); a PDF export is in [`dashboard/STUDENT.pdf`](dashboard/STUDENT.pdf).

| Page | For | Message |
|---|---|---|
| 1. Outcome Overview | Planning and senior leaders: is retention a problem worth acting on? | One in three students does not complete their degree |
| 2. First-Semester Indicators | Advisers: why the risk check runs after semester 1 | First-semester results provide the earliest warning of dropout |
| 3. Student Risk Factors | Student Financial Support and advisers: who needs what kind of help | Overdue tuition fees and mature-age entry are the strongest risk signals |
| 4. Support Recommendations | Advisers: who to contact first, and with what support | Early identification enables targeted academic and financial support |

<details>
<summary>Show all four dashboard pages</summary>

![Page 1](dashboard/screenshots/01_outcome_overview.png)
![Page 2](dashboard/screenshots/02_first_semester_indicators.png)
![Page 3](dashboard/screenshots/03_student_risk_factors.png)
![Page 4](dashboard/screenshots/04_support_recommendations.png)

</details>

## 6. Recommendations
1. **Run an end-of-semester-1 risk check.** Contact every flagged student before semester 2 starts, beginning with the High band. Students who passed no units are offered academic support (538 flagged students).
2. **Link Student Financial Support with advisers.** Overdue fees trigger a joint check-in that covers a payment plan as well as study progress (517 flagged students).
3. **Offer flexible options for mature students.** Flexible deadlines, part-time load and evening advising hours for students aged 25 and over (834 flagged students).
4. **Use the risk list to prioritise, not to decide.** The list tells advisers who to call first and why; the decision about what support to offer stays with the adviser and the student.
5. **Maintain the model.** Retrain on each new intake, and adjust the High/Medium cut-off to match adviser capacity: a lower cut-off catches more dropouts but adds more false alarms.

### Example contact list
The ten highest-risk students, as advisers would see them at the end of semester 1. The actual outcome is deliberately not shown, because in real use it is not yet known.

| Student ID | Course | Age group | Units passed in sem 1 | Fees up to date | Dropout probability | Suggested action |
|---|---|---|---|---|---|---|
| 2411 | Informatics Engineering | 25 and over | 0 of 5 | yes | >0.99 | Academic support; Flexible study options |
| 725 | Equinculture | 25 and over | 0 of 5 | no | >0.99 | Academic support; Financial support; Flexible study options |
| 3534 | Tourism | 25 and over | 0 of 6 | no | >0.99 | Academic support; Financial support; Flexible study options |
| 969 | Management (evening attendance) | 25 and over | 0 of 5 | no | >0.99 | Academic support; Financial support; Flexible study options |
| 717 | Equinculture | 25 and over | 0 of 5 | yes | >0.99 | Academic support; Flexible study options |
| 3668 | Management | 21-24 | 0 of 3 | no | >0.99 | Academic support; Financial support |
| 1573 | Management (evening attendance) | 25 and over | 0 of 5 | no | >0.99 | Academic support; Financial support; Flexible study options |
| 2688 | Informatics Engineering | 25 and over | 0 of 4 | no | >0.99 | Academic support; Financial support; Flexible study options |
| 1745 | Advertising and Marketing Management | 25 and over | 1 of 6 | no | >0.99 | Financial support; Flexible study options |
| 1856 | Advertising and Marketing Management | 25 and over | 0 of 6 | no | >0.99 | Academic support; Financial support; Flexible study options |

## 7. Ethics
- **Gender is context only.** Male students dropped out more (45% vs 25%), but gender is not used as a risk flag or as a reason to contact a student, because that would be discriminatory. The suggested actions use only study progress, fee status and age group, each linked to a concrete type of support.
- **Protected attributes in the model.** The risk model was trained on all enrolment variables available before semester 2, which include gender, nationality and special educational needs. Before any real use, these should be removed or the model tested for fairness (for example, comparing recall and false alarms across groups).
- **Age** is used only to offer flexible study options, never to exclude or deprioritise a student.
- **Human in the loop.** The risk score supports an adviser's judgement; it does not make decisions about students.
- **Governance.** Risk scores should be visible only to advisers and support staff, and students should be told how their data is used.

## 8. Limitations
- One institution in Portugal; results may not transfer to other universities.
- Students still "Enrolled" have no final outcome, so some of them may yet drop out or graduate.
- Findings are associations, not causes. In particular, the data does not show when fee status was recorded.
- The risk bands were checked on historical students; in practice the model would need to be re-checked on each new intake.
- The model includes gender, nationality and special educational needs as inputs and has not had a fairness review (see Ethics).
- GDP, unemployment and inflation take only one value per intake year, so they act as cohort markers and are not interpreted.

## 9. What this case demonstrates
- Framing an analysis around a business decision (whom to contact, and with what support) rather than around a model score.
- Reading data in context: separating real drivers from look-alike effects (age vs living away from home; student mix vs course).
- Communicating results to non-technical users through a Power BI dashboard with insight-led titles and consistent colour rules.

## 10. Repository contents

| Folder / file | Content |
|---|---|
| `GiaKhiemTruong_Portfolio_StudentDropout.pdf` | Four-page case study summary |
| `Student Data.ipynb` | Full analysis: validation, EDA, modelling, risk scores, findings |
| `data/` | Data dictionary and code lookup. The raw CSV is not committed; download it from the [UCI repository](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) into `data/data.csv` |
| `dashboard/` | Power BI file, PDF export, screenshots and design notes |
| `images/` | Charts used in this README |
| `docs/01_BRD.md` | Business requirements: objectives, scope, requirements, KPIs |
| `docs/02_user_stories.md` | User stories with acceptance criteria, traced to requirements and dashboard pages |
| `docs/03_process_maps.md` | As-Is and To-Be adviser process |
| `requirements.txt` | Python packages |

**To reproduce:** install the packages in `requirements.txt`, save the UCI file as `data/data.csv`, run the notebook top to bottom (it writes `data/risk_scores.csv`), then open `dashboard/STUDENT.pbix` and refresh.
