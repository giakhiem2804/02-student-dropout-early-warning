# Process Maps: Supporting At-Risk Students

Requirements (BR-xx) refer to the [BRD](01_BRD.md).

## As-Is: reactive support

```mermaid
flowchart LR
    subgraph S1["Student"]
        A[Struggles in semester 1] --> B{Asks for help?}
        B -- No --> C[Falls further behind<br/>or stops paying fees]
        C --> D[Withdraws or<br/>stops attending]
    end
    subgraph AD["Adviser"]
        B -- Yes --> E[Meets student]
        E --> F[General advice]
    end
    subgraph RG["Student Registry"]
        D --> G[Records dropout]
        G --> H[Adviser informed<br/>after the student has left]
    end
```

**Pain points**
1. **Support depends on the student asking.** Students who are struggling most are often the least likely to ask.
2. **Warning signs are recorded but not used.** Semester-1 results and overdue fees exist in the system before semester 2, but no one acts on them.
3. **Teams work separately.** Student Financial Support sees overdue fees, advisers see academic problems, and neither sees the full picture.

## To-Be: proactive end-of-semester-1 risk check

```mermaid
flowchart LR
    subgraph PA["Planning & Analytics"]
        A[Semester-1 results<br/>and fee status loaded] --> B[Risk score and band<br/>for every student]
        B --> C[Dashboard refreshed<br/>with suggested action]
    end
    subgraph AD["Adviser"]
        C --> D{Risk band}
        D -- High --> E[Personal contact<br/>within 2 weeks]
        D -- Medium --> F[Email or group<br/>check-in]
        D -- Low --> G[No action]
        E --> H{Suggested action}
        F --> H
        H -- Academic --> I[Study skills and<br/>tutoring referral]
        H -- Flexible study --> J[Reduced load or<br/>flexible deadlines]
        H -- Adviser check-in --> K[Follow-up meeting]
    end
    subgraph FS["Student Financial Support"]
        H -- Financial --> L[Payment plan<br/>or hardship support]
    end
    I --> M[Outcome recorded<br/>at end of semester 2]
    J --> M
    K --> M
    L --> M
```

**What changes and why**
| Change | Pain point solved | Requirement |
|---|---|---|
| Every student is scored at the end of semester 1, so contact no longer depends on the student asking | 1 | BR-01, BR-07 |
| Each flagged student comes with a suggested support type, so the first conversation is targeted | 1, 2 | BR-02 |
| Overdue fees route the student to Student Financial Support as well as the adviser | 3 | BR-03 |
| High band gets personal contact first, Medium band lighter outreach, to keep workload manageable | 2 | BR-01, BR-04 |
| Outcomes are recorded, so the bands can be checked and the model re-trained on each intake | 2 | BR-04 |
| The risk score prioritises contact only; the adviser and student decide on support. Gender is never a reason for contact | Ethics | BR-05 |
