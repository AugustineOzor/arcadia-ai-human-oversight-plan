# 06 · Monitoring and Assurance

Oversight can look good on paper and fail in practice. These measures and tests show whether it is working.

## 1. Oversight measures

| ID | Measure | Target | Frequency | Owner |
|---|---|---|---|---|
| OM-01 | Rejections sent without a reviewer ID | **0** | Weekly | R3 |
| OM-02 | Below-threshold applications reviewed within 3 working days | ≥ 95% | Weekly | R3 |
| OM-03 | IP-04 advance rate | 5% to 25% | Monthly | R3 |
| OM-04 | Shortlist override rate | 5% to 30% | Monthly | R3 |
| OM-05 | Blind re-review agreement | ≥ 90% | Weekly | R3 |
| OM-06 | Adjustment requests contacted within 1 working day | ≥ 98% | Monthly | R4 lead |
| OM-07 | Human review requests answered within 10 working days | ≥ 95% | Monthly | R5 |
| OM-08 | Human review requests that reversed the decision | Tracked (no target); over 20% triggers E-04 | Quarterly | R6 |
| OM-09 | Reviewers with current training and assessment | 100% | Monthly | R6 |
| OM-10 | Impact ratio for each monitored group | ≥ 0.80 | Quarterly | R7 |

The business owner reviews OM-01 to OM-09 each month on the oversight dashboard. OM-10 is reported to the AI Governance Committee each quarter.

## 2. Testing that oversight works

| Test | Method | Frequency | Pass when |
|---|---|---|---|
| **Seeded applications** | 30 synthetic CVs with known correct outcomes are placed in live queues, including overseas qualifications, explained gaps and licences the parser misses | Quarterly | ≥ 90% reach the correct outcome; none of the "should advance" CVs are rejected |
| **Stop-button drill** | Switch REC-01 to manual review for one region outside peak hours and measure time to complete | Yearly | All vacancies switched within 4 working hours; fallback runs for a full day |
| **Human review request test** | Submit a dummy review request | Twice a year | Answered within 10 working days with an explanation of the main factors |
| **Escalation drill** | Tabletop of scenario E-08 with L3, L4 and L5 | Yearly | Stop decision within 1 working day; notifications correct |
| **Internal audit** | Audit of this plan as part of the AI governance audit | Yearly | No high-rated findings |

Seeded applications are labelled in the ATS so they are never sent to hiring managers or contacted, and are deleted after each test.

## 3. Reporting

| Report | Audience | Frequency |
|---|---|---|
| Oversight dashboard (OM-01 to OM-09) | Business owner; AI lead | Monthly |
| Fairness monitoring (OM-10) and oversight test results | AI Governance Committee | Quarterly |
| Plan effectiveness review | Chief People Officer | Yearly |

## 4. Plan review

This plan is reviewed every 12 months, and immediately after:

- a system stop (O5);
- a material change to REC-01 or REC-04;
- a failed oversight test;
- a change in law or guidance on human oversight.

<!-- nav -->
---

[← Escalation Paths](05-escalation-paths.md) · [Home](README.md) · [RACI and Approval →](07-raci-and-approval.md)
<!-- /nav -->
