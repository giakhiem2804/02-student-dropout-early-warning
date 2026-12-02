# User Stories

Each story links to a business requirement in the [BRD](01_BRD.md) and to the dashboard page that delivers it.

## US-01: Prioritised contact list
**As an** Academic Adviser, **I want** to see which students are at High or Medium risk at the end of semester 1, **so that** I can contact the highest-risk students before semester 2 starts.

- **Given** semester-1 results are loaded, **when** I open the dashboard, **then** I see how many students are flagged (High + Medium) and how many are in each band.
- **Given** a student is flagged, **then** their risk band is based only on data available before semester 2.
- **Given** I hover over a student on the scatter chart, **then** I see their student ID, units passed and dropout probability.

## US-02: Suggested support
**As an** Academic Adviser, **I want** each flagged student to come with a suggested type of support, **so that** my first conversation addresses their likely problem.

- **Given** a flagged student passed no units in semester 1, **then** the suggested action includes *Academic support*.
- **Given** a flagged student has overdue fees, **then** it includes *Financial support*; **given** they are 25 or over, **then** it includes *Flexible study options*.
- **Given** none of these apply, **then** the suggested action is *Adviser check-in*.
- **Given** any student, **then** gender is never used in the suggested action.

## US-03: Students with overdue fees
**As a** Student Financial Support officer, **I want** to see flagged students whose fees are overdue, **so that** I can offer a payment plan before they leave.

- **Given** I view the support chart, **then** I see the number of flagged students who need financial support (517).
- **Given** I view the risk factors page, **then** I see the dropout rate for fees overdue vs paid, overall and by age group.

## US-04: Can we trust the list?
**As a** Planning Analyst, **I want** to see how well the risk bands matched actual outcomes, **so that** leaders can decide whether to rely on the list.

- **Given** historical students, **when** I view the risk band chart, **then** I see the actual outcome split for each band (High: 79% dropped out).
- **Given** the recall card, **then** I see the share of dropouts that were flagged (89.7%).
- **Given** the scores shown, **then** they are out-of-fold, so no student was scored by a model trained on their own outcome.

## US-05: Where dropout is concentrated
**As a** Course Coordinator, **I want** to compare dropout across courses and student groups, **so that** I can see whether my course needs extra support.

- **Given** I open the overview page, **then** I see dropout rate by course, sorted from highest to lowest.
- **Given** I select an age group or gender in the slicers, **then** all visuals on the page update.
- **Given** a course has very few students, **then** its rate is read with caution (noted in the README).

## Traceability
| Story | Requirement | Dashboard page | Status |
|---|---|---|---|
| US-01 | BR-01 | 4. Support Recommendations | Delivered |
| US-02 | BR-02, BR-05 | 4. Support Recommendations | Delivered |
| US-03 | BR-03 | 3. Student Risk Factors, 4. Support Recommendations | Delivered |
| US-04 | BR-04 | 4. Support Recommendations | Delivered |
| US-05 | BR-06 | 1. Outcome Overview | Delivered |
| — | BR-07 | 2. First-Semester Indicators | Delivered |
| — | BR-08 | — | Not built in the prototype; an example contact list is in the case README |
