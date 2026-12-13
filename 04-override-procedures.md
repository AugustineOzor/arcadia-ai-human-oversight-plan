# 04 · Override Procedures

An **override** is any human decision that departs from what the AI's output suggests. Overrides are how human judgement corrects the system, so they must be easy, recorded and learned from.

## 1. Types of override

| Type | Example | Who can do it | Approval needed |
|---|---|---|---|
| **O1 Individual: advance** | Shortlist or advance a candidate who scored low | R1, R2, R5 | None. Reason code required |
| **O2 Individual: hold back** | Reject a candidate who scored in the top 20 | R2 | None. Reason code required |
| **O3 Correct the input** | Fix a parsing error and re-score | R1 | None. Correction logged |
| **O4 Vacancy pause** | Stop using scores for one vacancy and review all applications manually | R3, R6 | R3 or R6 decides; logged |
| **O5 System stop** | Suspend REC-01 or REC-04 for all vacancies | R6 business owner; Chief People Officer; Chief Risk Officer can order it | Decision recorded; AI Governance Committee informed the same day |

Changing a threshold, pass mark or job template is **not** an override. It is a material change and goes through the [approval process](https://github.com/AugustineOzor/arcadia-ai-governance-policy).

## 2. Individual overrides (O1, O2, O3)

| Step | Action |
|---|---|
| 1 | Reviewer reads the full application |
| 2 | Reviewer decides, using the job criteria, not the score |
| 3 | If the decision differs from the AI's suggestion, reviewer selects a **reason code** and adds a short note |
| 4 | ATS records reviewer ID, time, decision, reason code and note |
| 5 | Overrides with reason RC-06 (parsing error) or RC-02 (overseas qualification) are sent automatically to the HR Systems Manager for correction |

### Reason codes

| Code | Reason |
|---|---|
| RC-01 | Relevant experience not recognised by the system |
| RC-02 | Overseas or non-standard qualification |
| RC-03 | Employment gap explained (caring, illness, study, other) |
| RC-04 | Licence or certification held or in progress |
| RC-05 | Adjustment needed or provided |
| RC-06 | CV parsing error |
| RC-07 | Top-ranked candidate does not meet an essential criterion |
| RC-08 | Other (note required) |

## 3. Vacancy pause (O4)

| When | Who | Steps |
|---|---|---|
| A vacancy shows a pattern, for example many advances with the same reason code, or a job profile error | R3 AI lead or R6 business owner | 1. Switch the vacancy to manual review in the ATS. 2. Notify the recruiter. 3. Log reason. 4. Fix the cause (template, profile or parsing). 5. Re-enable scoring with R6 approval |

## 4. System stop (O5)

The "stop button". Used when the system may be causing harm across vacancies.

| Trigger examples | Steps | Time limit |
|---|---|---|
| Impact ratio below 0.70 for any group in monitoring | 1. Business owner (or ordering executive) decides to stop | Decision within 1 working day of the trigger |
| Evidence the system is rejecting or ranking on a protected characteristic | 2. HR Systems Manager switches all vacancies to manual review | Within 4 working hours of the decision |
| Vendor change released without approval | 3. Inform recruiters, AI governance lead, DPO and the AI Governance Committee | Same day |
| Data breach involving the system | 4. Inform the vendor (EU AI Act Art. 26(5) for high-risk systems) | Within 1 working day |
| | 5. Root cause analysis and fix; restart only with business owner and AI Governance Committee approval | Report within 10 working days |

**Fallback:** during a stop, recruiters review applications manually in date order, with extra coordinators from the screening pool. The fallback is tested once a year.

## 5. Monitoring override rates

Override rates show whether oversight is real.

| Measure | Healthy range | Too low means | Too high means | Action if outside range |
|---|---|---|---|---|
| IP-04 advance rate (below-threshold candidates advanced by reviewers) | 5% to 25% | Possible rubber-stamping | Threshold or model may be unfit | R3 investigates; escalate to R6 if outside range 2 months running |
| IP-03/IP-06 override rate (shortlist differs from ranking) | 5% to 30% | Over-reliance on ranking | Ranking may not reflect job criteria | As above |
| Share of overrides by reason code | No single code over 40% | – | A specific weakness (for example parsing) | Fix the cause with the vendor |
| Weekly blind re-review agreement (IP-09) | ≥ 90% | – | Reviewers disagree with each other | Retrain reviewers; review guidance |

## 6. Learning from overrides

| Frequency | Action | Owner |
|---|---|---|
| Monthly | Override report by reason code, vacancy and reviewer | R3 |
| Quarterly | Patterns shared with HireMatrix as feedback; parsing fixes and equivalence table updates | HR Systems Manager |
| Before any model retraining | Override data reviewed to check the new model fixes known weaknesses | R6, with AI governance lead |

<!-- nav -->
---

[← Intervention Points](03-intervention-points.md) · [Home](README.md) · [Escalation Paths →](05-escalation-paths.md)
<!-- /nav -->
