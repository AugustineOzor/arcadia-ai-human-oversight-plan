# 05 · Escalation Paths

## 1. Escalation levels

| Level | Who | Escalate here when |
|---|---|---|
| **L1** | R1 / R2 / R4 / R5 reviewers | Starting point for any concern |
| **L2** | Talent Acquisition AI lead (R3) | A concern goes beyond one candidate, or a reviewer is unsure |
| **L3** | Head of Talent Acquisition, business owner (R6) | A pattern, a vacancy pause, or a possible need to stop the system |
| **L4** | AI governance lead (R7), Group DPO, Employment Counsel | Fairness thresholds breached, legal or data protection issues, vendor non-compliance |
| **L5** | Chief People Officer (executive accountable); AI Governance Committee; Chief Risk Officer | System stop, regulatory notification, serious harm, or a decision above the business owner's authority |

## 2. Triggers and routes

| # | Trigger | First to | Then | Time limit | Possible outcome |
|---|---|---|---|---|---|
| E-01 | A reviewer thinks a score is clearly wrong for one candidate | L1 overrides | – | Immediate | Override (O1/O2) |
| E-02 | The same problem appears for 3 or more candidates in a vacancy | L2 | L3 if not fixed in 2 days | 1 working day | Vacancy pause (O4); profile fix |
| E-03 | Below-threshold review backlog over 3 working days | L2 | L3 | Same day | Extra reviewers; rejections held |
| E-04 | Override rate outside the healthy range for 2 months | L2 | L3 | 5 working days | Investigation; retraining; model review |
| E-05 | Candidate complaint alleging discrimination or unfairness | L3 | L4 (Employment Counsel) | 2 working days | Human review (IP-07); legal assessment |
| E-06 | Adjustment request missed or delayed | L2 | L3; L4 (Employment Counsel) if a candidate was disadvantaged | 1 working day | Contact candidate; process fix |
| E-07 | Quarterly impact ratio below 0.80 for any group | L4 (AI governance lead) | L3 and L5 (AI Governance Committee) | 5 working days | Investigation within 20 working days (policy) |
| E-08 | Impact ratio below 0.70, or evidence of ranking on a protected characteristic | L3 and L4 together | L5 | **1 working day** | **System stop (O5)** |
| E-09 | Vendor releases a change or enables a feature without approval | L3 | L4; L5 | Same day | Block change; system stop if not reversible |
| E-10 | Personal data incident involving the system | L4 (DPO) | L5 | Within 24 hours of discovery | Data breach procedure; regulator notification within 72 hours if required |
| E-11 | Serious incident (for example unlawful discrimination at scale) | L5 | Vendor (provider) and, for EU roles, the market surveillance authority via the provider's process | Without undue delay | Stop; notifications under EU AI Act Art. 26(5) and Art. 73 |
| E-12 | Reviewer feels pressured to reject quickly or to follow scores | L2, or directly L4 | – | Any time; can be anonymous | Workload and culture review |

## 3. Escalation flow

```
Reviewer (L1) ──► AI lead (L2) ──► Business owner (L3) ──► AI governance / DPO / Legal (L4) ──► CPO, AI Governance Committee, CRO (L5)
                     │                    │                              │
                     │                    └── vacancy pause (O4)        └── fairness, legal and data issues
                     └── backlog, single-vacancy issues                  
Any level can go straight to L4 for discrimination, data or wellbeing concerns, and straight to L5 for serious harm.
```

## 4. Worked scenarios

### Scenario A · Driving vacancy in Rotterdam

A screening reviewer advances 9 of 30 below-threshold candidates for an HGV driver vacancy, all with reason RC-04 (licence held). **E-02 applies.** The AI lead finds that Dutch "rijbewijs C" licences are not mapped to the licence field. She pauses scoring for that vacancy (O4) the same day and asks HR Systems to fix the mapping. All Dutch driving vacancies are checked; 2 more are paused. Scoring is re-enabled after a test with 20 Dutch CVs.

### Scenario B · Quarterly fairness result

Quarterly monitoring shows an impact ratio of **0.76** for candidates aged 50+ in warehouse roles. **E-07 applies.** The AI governance lead informs the business owner and the AI Governance Committee within 5 working days. The investigation finds that a new job template re-introduced "5+ years' recent experience". The template is fixed under IP-01 and affected candidates are re-reviewed.

### Scenario C · Unapproved vendor update

HireMatrix release notes show a new "culture fit" score switched on by default. **E-09 applies.** The business owner blocks the feature the same day through the vendor admin console, confirms no candidates were scored with it, and the AI governance lead records the incident. Procurement raises the breach of the change-notice clause with the vendor.

## 5. Contacts

| Level | Role | Contact route |
|---|---|---|
| L2 | Talent Acquisition AI lead | ATS "escalate" button; Teams channel #ta-ai-oversight |
| L3 | Head of Talent Acquisition | Direct; deputy: Head of HR Operations |
| L4 | AI governance lead; DPO; Employment Counsel | ai-governance@arcadia.example; dpo@arcadia.example |
| L5 | Chief People Officer; AI Governance Committee secretary | Via the AI governance lead; out of hours via the incident line |
| Anonymous | Speak-up line | For E-12 and any concern staff do not want to raise directly |

<!-- nav -->
---

[← Override Procedures](04-override-procedures.md) · [Home](README.md) · [Monitoring and Assurance →](06-monitoring-and-assurance.md)
<!-- /nav -->
