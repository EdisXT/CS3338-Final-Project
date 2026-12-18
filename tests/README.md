# Aqua Robotics — TestRail documentation

CS3338 · Group 7 · Edis Aviles and Juan Cardenas II

These four original TestRail Run Summary PDF exports record the design-level
assessment of the proposed Robot Directional Control System. They are not
evidence of executable software, deployed services or physical robot testing.

| Run | Export | Cases | Passed | Blocked |
| --- | --- | ---: | ---: | ---: |
| Snapshot 2 — Authentication and Access | [PDF](Snapshot2_TestRail_Report.pdf) | 8 | 7 | 1 |
| Snapshot 3 — Robot Control and Feedback | [PDF](Snapshot3_TestRail_Report.pdf) | 8 | 6 | 2 |
| Snapshot 4A — Integration and Regression | [PDF](Snapshot4A_TestRail_Report.pdf) | 6 | 5 | 1 |
| Snapshot 4B — Security and Reliability | [PDF](Snapshot4B_TestRail_Report.pdf) | 6 | 5 | 1 |
| Total | | 28 | 23 | 5 |

All 28 cases have recorded statuses; 82.1% passed the design review.
The runs were open when exported. No runtime testing was performed.
Snapshot 4 is divided into two reports to meet the four-report submission format.

## Case definitions

- [Snapshot 2 CSV](Snapshot2_TestRail_Cases.csv)
- [Snapshot 3 CSV](Snapshot3_TestRail_Cases.csv)
- [Snapshot 4A and 4B CSV](Snapshot4_TestRail_Cases.csv)

## Blocked cases

- S2-05: logout invalidation required design clarification.
- S3-06 and S3-07: Stop priority and command failure feedback required clarification.
- S4A-06: deployable integration readiness was not verified.
- S4B-06: physical fail-safe readiness was not verified.

Snapshot 4 assesses revised design documentation; it does not establish that
previously blocked runtime behavior works.
