# Business Requirements Document: Student Dropout Early Warning

> Simulated business scenario built on public data. Targets are illustrative.

## 1. Background and problem
About one in three students (32%) leaves before completing their degree. Advisers usually learn that a student is struggling only after they fail or withdraw, when it is too late to help. Semester-1 results and fee status are already recorded by the institution, but nobody uses them to decide whom to contact.

## 2. Objectives
| # | Objective | Measure | Target (illustrative) |
|---|---|---|---|
| O1 | Identify at-risk students before semester 2 | Share of future dropouts flagged at the end of semester 1 | ≥ 85% (model achieves 89.7%) |
| O2 | Contact flagged students in time | Share of flagged students contacted within 2 weeks of semester-1 results | 100% of High band, ≥ 80% of Medium band |
| O3 | Reduce dropout | Dropout rate of each new intake | From 32% to below 28% within two intakes |
| O4 | Keep adviser workload manageable | Share of eventual graduates flagged (false alarms) | ≤ 25% (model: 21.7%) |

## 3. Scope
**In scope**
- A risk score and risk band for every student, using data available before semester 2 (enrolment, financial and semester-1 results).
- A suggested support type per flagged student (academic, financial, flexible study, adviser check-in).
- A Power BI dashboard for advisers, Student Financial Support, course coordinators and planning.

**Out of scope**
- Automatic decisions about students (e.g. enrolment restrictions); the score only prioritises contact.
- Semester-2 data (it arrives too late to act on).
- Building the support services themselves.
- Live integration with the student records system (the prototype uses a static extract).

## 4. Stakeholders
| Stakeholder | Interest | Needs from this work |
|---|---|---|
| Student Success / Academic Advisers | Reach at-risk students early | Prioritised list with the reason and suggested support for each student |
| Student Financial Support | Help students with fee problems | Flagged students with overdue fees |
| Faculty / Course Coordinators | Improve retention in their courses | Dropout rate by course and its drivers |
| University Planning & Analytics | Institution-wide retention reporting | Dropout trends, segments and model reliability |

## 5. Business requirements
| ID | Requirement | Priority | Stakeholder |
|---|---|---|---|
| BR-01 | Produce a risk band (High / Medium / Low) for every student at the end of semester 1, using only data available before semester 2 | Must | Advisers |
| BR-02 | Show each flagged student's suggested support type, derived from semester-1 progress, fee status and age group | Must | Advisers |
| BR-03 | Show how many flagged students have overdue fees, and how fee status relates to dropout, so Student Financial Support can plan outreach | Must | Financial Support |
| BR-04 | Show how reliable the risk bands are (share of each band that actually dropped out; share of dropouts flagged) | Must | Planning & Analytics |
| BR-05 | Gender must not be used as a risk flag or as a reason to contact a student | Must | All |
| BR-06 | Show dropout rate by course, age group, fee status and scholarship | Should | Course Coordinators, Planning |
| BR-07 | Show semester-1 warning signs (units passed vs final outcome) to explain why the list is triggered after semester 1 | Should | Advisers, Planning |
| BR-08 | Export the contact list for use outside Power BI | Could | Advisers |

## 6. KPIs and baseline
Baseline from the historical data (4,424 students).

| KPI | Baseline |
|---|---|
| Dropout rate | 32.1% |
| Still enrolled at end of normal duration (late graduation) | 17.9% |
| Students who passed no units in semester 1 / of whom dropped out | 538 / 493 |
| Dropout rate: fees overdue vs fees paid | 86.6% vs 24.7% |
| Students flagged (High + Medium) | 2,341 (53% of students) |
| Dropouts flagged (recall) | 89.7% |
| High band that actually dropped out (precision) | 79.1% |
| Graduates flagged (false alarms) | 21.7% |

## 7. Assumptions and constraints
- Data covers one institution in Portugal; patterns may differ elsewhere.
- Semester-1 results and fee status are available within two weeks of the end of semester 1.
- The timing of fee status is not recorded, so it is treated as a warning sign, not a cause.
- Advisers have capacity to contact the High band first; the Medium band may need group or email outreach.
- The model includes gender, nationality and special educational needs as inputs; a fairness review is required before real use.
- Student data is personal information and must be handled under the institution's privacy policy.
