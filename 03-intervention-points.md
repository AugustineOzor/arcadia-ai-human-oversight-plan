# 03 · Intervention Points

An intervention point is a place in the process where a person **must** or **can** step in before an outcome reaches a candidate. Each has a trigger, a reviewer, what they check, the decisions they can take, a time limit and a record.

## Map

```
Before use      IP-01 Job profile and threshold check
                  │
Application ──► IP-02 Parsing exception ──► Scoring ──┬─► IP-03 Ranking and middle-band review ──► IP-06 Shortlist sign-off ──► Interview
                  │                                    └─► IP-04 Below-threshold review (mandatory) ──► Rejection only after review
                  ├─► IP-05 Adjustment request (any stage)
Assessment ───► IP-08 Aptitude near-miss review
After decision  IP-07 Candidate asks for human review
Ongoing         IP-09 Quality and fairness checkpoints     IP-10 Change control and system stop
```

## Intervention points

| ID | Intervention point | Type | Trigger | Reviewer | What they check | Decisions available | Time limit | Record |
|---|---|---|---|---|---|---|---|---|
| **IP-01** | Job profile and threshold check | In command | New vacancy template, or change to requirements | R2 recruiter; R3 approves templates | Requirements are job-relevant (no unnecessary "years of experience"); essential criteria are clear | Approve profile; remove criteria; ask R6 for a template change | Before the advert goes live | Profile approval in ATS |
| **IP-02** | Parsing exception | In the loop | Parser confidence below 80%, a qualification not recognised, or a non-standard CV format | R1 screening reviewer | Correct missing or wrong fields; map overseas qualifications using the equivalence table | Correct and re-score; send straight to recruiter review | 2 working days | Corrected fields and reviewer ID |
| **IP-03** | Ranking and middle-band review | In the loop | Every vacancy | R2 recruiter | The top 20 **and** the next 30 (or all, if fewer), reading the application, not just the score | Shortlist; reject with a reason; mark for later | Before shortlist sign-off | Decision and reason per candidate |
| **IP-04** | **Below-threshold review** | **In the loop (mandatory)** | Score below 40 | R1 screening reviewer | Does the candidate meet the essential criteria? Any sign of parsing error, overseas qualification, explained gap or licence in progress? | Advance to recruiter review; confirm rejection | **3 working days**. No rejection is sent until reviewed | Reviewer ID, decision, reason code if advanced |
| **IP-05** | Adjustment request | In the loop | Candidate mentions disability, adjustments or accessibility on the form or in the chatbot | R4 adjustments coordinator | What adjustment is needed; whether automated steps should be skipped | Arrange adjustment; route candidate past automated scoring to a recruiter | **1 working day** to contact the candidate | Adjustment log (restricted access) |
| **IP-06** | Shortlist sign-off | In the loop | Recruiter submits a shortlist | R2 recruiter, with hiring manager | Shortlist is based on the job criteria; any candidate shortlisted or excluded against the score has a reason | Confirm shortlist; add or remove candidates | Before interview invitations | Shortlist record |
| **IP-07** | Candidate asks for human review | In the loop | Candidate requests a review via the link in every rejection email, or by email or chatbot | R5 human review officer | Fresh review of the full application without seeing the original decision first | Reinstate; confirm the decision with an explanation of the main factors | **10 working days** | Request, review, outcome, reply sent |
| **IP-08** | Aptitude near-miss review (REC-04) | In the loop | Test score within 5 points below the pass mark, or a candidate who had an adjustment | R2 recruiter | Test conditions, adjustments given, relevant experience | Advance to interview; confirm outcome | 3 working days | Decision and reason |
| **IP-09** | Quality and fairness checkpoints | On the loop | Weekly, monthly and quarterly schedules | R3 weekly; R6 monthly; R7 quarterly | Weekly: sample of 25 confirmed rejections re-reviewed blind. Monthly: dashboard (override rates, backlog, review times). Quarterly: impact ratios by group | Correct individual cases; escalate patterns | As scheduled | QA log; dashboard; monitoring report |
| **IP-10** | Change control and system stop | In command | Vendor release, model retraining, threshold change, or an escalation that calls for a stop | R6 business owner | Is the change approved? Is the system causing harm? | Approve or block change (via approval process); pause a vacancy; suspend the system | Change: before release. Stop: within 1 working day of the decision | Change record; suspension record |

## The most important intervention point: IP-04

IP-04 replaces the automatic rejection of about 51,000 candidates a year.

| Rule | Detail |
|---|---|
| No rejection without review | The ATS cannot send a rejection email unless a reviewer ID is recorded |
| CV first, score second | The reviewer sees the application before the score and main factors |
| Prompts on known weak spots | The review screen flags employment gaps, overseas qualifications, low parser confidence and licence fields |
| Advance when in doubt | If the reviewer is unsure, the candidate goes to a recruiter |
| Backlog limit | If any application waits more than 3 working days, R3 adds reviewers (see [capacity plan](02-human-reviewers.md)) |

<!-- nav -->
---

[← Human Reviewers](02-human-reviewers.md) · [Home](README.md) · [Override Procedures →](04-override-procedures.md)
<!-- /nav -->
