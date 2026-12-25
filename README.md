# Beyond CampUS · From product question to a live service

**Hypothesis: giving families a report grounded in their circumstances could help them make a more informed study-abroad decision and prepare for a consultation.**

[Live service · Korean](https://beyondcampus.co.kr/) · [Delivery improvement case · English](https://danny-product-demos.dlee21.chatgpt.site/beyond-campus.html) · [Public case-page source](demo/index.html)

## One-minute review

Open the live service to see the sample report and the path to a consultation. You can review the landing page, sample report and service explanation without submitting personal information. The service targets Korean families and uses Korean UI.

## My role

As the owner of this personal business, I defined the customer problem, questionnaire and report structure, user journey, consultation path, operational requirements and acceptance criteria. I used AI development tools throughout implementation, deployment and iteration.

| Product decision | Rationale | Trade-off |
| --- | --- | --- |
| Start with the family's decision, ahead of school recommendations | Consider student strengths, environment, timing and family constraints together | A questionnaire cannot guarantee an education outcome |
| Deliver a useful report before a consultation | Help families understand their circumstances first | Report generation and delivery add operating costs |
| Account for parent and student perspectives | Provide a starting point for family discussion | Distinguish a single respondent's view from paired responses |
| Track delivery separately from submission | A submitted request does not mean the result was received | Requires retries, exception handling and operator review |

## Representative improvement: delivery is part of the product

| Risk addressed | Implementation reviewed |
| --- | --- |
| Failed delivery receives no follow-up | Retry queue based on failure type |
| A delayed response is treated as a definite failure | Separate unknown-delivery state |
| Concurrent jobs send duplicates | Acquire the job before processing |
| Repeated failure goes unnoticed | Three-attempt cap and new-attention count |

These are risks addressed by the design, not measured incident frequencies.

### Evidence reviewed · December 25, 2026

- Private source commit: `e524bc449bfc762b9e1b4bf179379f9c89dcfce1`.
- Files reviewed: `lib/report-retry.ts`, `scripts/check-report-retry.mjs`.
- Existing test scenarios cover recovery after failure, duplicate prevention, retry limits, unknown delivery, authorization and duplicate notifications.
- This portfolio review did not execute that integration suite or verify real customer inboxes or conversion effects.

### Public link check · December 26, 2026

The service link opened `https://beyondcampus.co.kr/`, displaying the landing page, sample report and consultation information. No application, email or payment was submitted.

## What this demonstrates

This case shows product ownership across input, result delivery and operations. The public HTML is a case-study page; the operational application's code remains private. For a small JavaScript implementation you can inspect directly, see the [dashboard prototype](https://github.com/ddlee12/life-dashboard-portfolio).

## Proposed customer experiment · not yet run

**Question:** does the report help a family explain what they need to check before a consultation?

- Show a sample report to five target families and ask each to describe the conditions they would investigate next.
- Proposed decision rule: if four families identify specific conditions, proceed to a study using reports based on their own responses. If answers remain vague, revise the first-page recommendation and conditions first.
- Then measure questionnaire starts, completions, result receipt and consultation requests separately.

This is a proposed experiment, not evidence of improved conversion or revenue.

## Public scope

Applicant responses, reports, contact details, API keys, databases, backups, operational code and original Git history remain private.
