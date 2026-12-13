# 01 · Oversight Model

> **Fictional case study.** Arcadia Freight Group, its people, vendors, systems and figures are invented for this portfolio. Laws and frameworks referenced are real. Nothing here is legal advice.

| Field | Value |
|---|---|
| Plan ID | ARC-HOP-REC-01 |
| Systems covered | REC-01 AI Recruitment Assistant; REC-04 Aptitude test scoring |
| Plan owner | Head of Talent Acquisition (business owner) |
| Prepared by | AI governance lead (author of this repository) |
| Approved | Chief People Officer, 22 January 2027 |
| Effective | 1 February 2027 |
| Required by | AI Governance Policy section 7.3 ("human oversight design" for High-tier systems) |

## 1. Why a human oversight plan

Before this programme, the AI Recruitment Assistant rejected about **51,000 candidates a year with no person involved**, and recruiters rarely looked beyond the top of the ranking. The AI governance policy now prohibits AI-only rejections (section 6.3(c)). This plan sets out **how** people oversee the system in practice: who reviews, where they step in, how they override, and when they escalate.

**Series:** [Step 1 · Inventory](https://github.com/AugustineOzor/arcadia-ai-recruitment-governance) → [Step 2 · Impact assessment](https://github.com/AugustineOzor/arcadia-ai-recruitment-impact-assessment) → [Step 3 · Governance policy](https://github.com/AugustineOzor/arcadia-ai-governance-policy) → **Step 4 · Human oversight plan**

## 2. What good oversight must achieve

Based on EU AI Act Article 14 (which sets what high-risk systems must enable) and Article 26(2) (which requires deployers to assign oversight to competent people with the necessary authority and support), Arcadia's reviewers must be able to:

| # | Capability | How this plan delivers it |
|---|---|---|
| 1 | **Understand** what the system can and cannot do | Reviewer training on scores, known limits and bias findings ([reviewers](02-human-reviewers.md)) |
| 2 | **Stay alert to automation bias** | Minimum review numbers, blind spot checks, override monitoring |
| 3 | **Interpret** outputs correctly | Main factors shown with each score; parsing confidence flags |
| 4 | **Decide not to use** or to disregard an output | Override with a reason code, no approval needed ([override procedures](04-override-procedures.md)) |
| 5 | **Intervene or stop** the system | Vacancy pause and system stop procedures |

## 3. Oversight levels

| Level | Meaning | Where Arcadia uses it |
|---|---|---|
| **Human in the loop** | A person must act before the outcome happens | Every rejection; every shortlist; every interview invitation |
| **Human on the loop** | People monitor the system while it runs and can step in | Weekly QA samples; monthly fairness dashboard |
| **Human in command** | People decide whether, when and how the system is used at all | Business owner and AI Governance Committee: thresholds, roles in scope, suspension |

## 4. Design principles

1. **No AI-only rejections.** A trained person looks at every application before it is rejected.
2. **The score is advice, not a decision.** Reviewers judge the application, not the score.
3. **Overriding is normal and expected.** Nobody is penalised for disagreeing with the AI. A very low override rate is treated as a warning sign.
4. **Oversight must work in peak season.** Reviewer capacity is planned for October to December, when volumes are highest.
5. **Every human decision leaves a record.** Who reviewed, what they decided and why.
6. **Clear routes upward.** Every reviewer knows who to tell and how fast.

## 5. Frameworks

| Framework | Requirement | Section of this plan |
|---|---|---|
| EU AI Act | Art. 14 human oversight (provider design); Art. 26(2) competent people with authority; Art. 26(5) monitor and inform the provider; Art. 26(11) inform people affected | All |
| GDPR / UK GDPR | Art. 22 safeguards: human intervention, the right to contest | Intervention points IP-04, IP-07 |
| Microsoft Responsible AI Standard | A5 Human oversight and control; RS2 failures and remediations | All |
| NIST AI RMF | GOVERN 3.2 (human-AI roles), MAP 3.5 (human oversight processes), MANAGE 2.4 (disengage or deactivate) | Reviewers, overrides, escalation |
| ISO/IEC 42001 | A.9.3 objectives for responsible use; A.6.2.6 operation and monitoring | Monitoring and assurance |

Microsoft's Responsible AI resources ([link](https://lnkd.in/grfbNn9R)) informed the structure of this plan.

<!-- nav -->
---

[Home](README.md) · [Human Reviewers →](02-human-reviewers.md)
<!-- /nav -->
