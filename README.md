<p align="center">
  <img src="assets/arcadia-ai-human-oversight-plan-banner.jpg" alt="Arcadia Freight Group: human oversight plan for the AI Recruitment Assistant" width="100%">
</p>

# Arcadia Freight Group · Human Oversight Plan

**Scenario:** an organisation deploys an AI Recruitment Assistant that screens CVs and shortlists candidates. It used to reject about 51,000 candidates a year with no person involved. This plan puts people back in control: **who reviews, where they step in, how they override and when they escalate**.

![EU AI Act](https://img.shields.io/badge/EU%20AI%20Act-Art.%2014%20%C2%B7%2026-003399)
![GDPR](https://img.shields.io/badge/GDPR-Art.%2022-444)
![Microsoft RAI](https://img.shields.io/badge/Microsoft%20RAI-A5%20Human%20oversight-1f3a5f)
![NIST AI RMF](https://img.shields.io/badge/NIST-AI%20RMF%20MANAGE%202.4-1f3a5f)

> **Fictional case study.** Arcadia Freight Group, its people, vendors, systems and figures are invented. Laws and frameworks are real. Nothing here is legal advice.

**Series:** [Step 1 · Inventory](https://github.com/AugustineOzor/arcadia-ai-recruitment-governance) → [Step 2 · Impact assessment](https://github.com/AugustineOzor/arcadia-ai-recruitment-impact-assessment) → [Step 3 · Governance policy](https://github.com/AugustineOzor/arcadia-ai-governance-policy) → **Step 4 · Human oversight plan**

---

## What was delivered

| Task | Document | Result |
|---|---|---|
| Set the model | [Oversight model](01-oversight-model.md) | 5 oversight capabilities; human in the loop, on the loop and in command; 6 design principles |
| **Assign human reviewers** | [Human reviewers](02-human-reviewers.md) | 7 reviewer roles with authority, training, certification and a peak-season capacity plan |
| **Define intervention points** | [Intervention points](03-intervention-points.md) | 10 intervention points, each with trigger, reviewer, checks, decisions, time limit and record |
| **Establish override procedures** | [Override procedures](04-override-procedures.md) | 5 override types from one candidate to a full system stop; 8 reason codes; healthy override ranges |
| **Document escalation paths** | [Escalation paths](05-escalation-paths.md) | 5 levels, 12 triggers with time limits, 3 worked scenarios |
| Prove it works | [Monitoring and assurance](06-monitoring-and-assurance.md) | 10 oversight measures; seeded-CV tests, stop-button drill and escalation drill |
| Own it | [RACI and approval](07-raci-and-approval.md) | One accountable role per activity; signed approval |

## Key controls

| Control | Detail |
|---|---|
| **IP-04 Below-threshold review** | No rejection email can be sent without a reviewer ID; reviewer sees the CV before the score |
| **IP-07 Human review on request** | Link in every rejection email; independent reviewer; answer within 10 working days |
| **O5 System stop** | All vacancies switched to manual review within 4 working hours of the decision |
| **Override monitoring** | Advance rates below 5% suggest rubber-stamping; above 25% suggest the model is unfit |
| **E-08 Fairness trigger** | Impact ratio below 0.70 for any group leads to a stop decision within 1 working day |

## Skills demonstrated

- Designing human oversight that meets EU AI Act Articles 14 and 26 and GDPR Article 22
- Reviewer roles, competence and capacity planning
- Intervention points with clear triggers, decisions and time limits
- Override and stop procedures with reason codes and monitoring
- Escalation design with tested scenarios
- Measuring whether oversight works, not just whether it exists

## Author

**Augustine Ozor** · AI Governance and GRC
[LinkedIn](https://www.linkedin.com/in/augustinetettehozor/) · [Portfolio](https://augustineozor.github.io)
