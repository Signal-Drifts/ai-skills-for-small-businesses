# 20 AI skills for business operations

[All collections](../) · [Plan the week](#plan-the-week) · [Manage client work](#manage-client-work) · [Handle support](#handle-support) · [Check money and stock](#check-money-and-stock) · [Make work repeatable](#make-work-repeatable)

An invoice reminder can embarrass you if the customer paid yesterday. Start with two sample records and one payment. A useful result should tell you which invoice to leave alone.

```text
Cutoff date: January 15, 2027. Both invoices were due January 10.
Invoice 101, Cedar, $240. Payment received January 14, $240, ref 101.
Invoice 102, Maple, $350. No payment in this export.
Match payments by invoice number. List follow-ups for review. Send nothing.
```

**Expected result.** Exclude 101. Flag 102 as five days past due in this export. Check for a transfer or dispute outside the export before contacting Maple.

## Set up one task

**Try it first.** Paste the sample into an ordinary chat. For any card below, put its quoted prompt above a few redacted rows or notes. This lets you test the reasoning without authorizing an account. A chat cannot see missing records.

**Use the source workflow.** The bold word names the [Anthropic role plugin](https://github.com/anthropics/knowledge-work-plugins). In Claude Code, enter `/plugin marketplace add anthropics/knowledge-work-plugins`, then `/plugin install operations@knowledge-work-plugins`. Substitute the bold plugin name for `operations` when needed. Reopen the session, describe the task and include the skill name. Check the linked source and review any requested connections first. If a plugin is unavailable, use the sample approach.

**Protect your records.** Prefer a test workspace and read-only access. Some plugins can update records, queue emails or submit documents. Keep sending, purchasing, posting and live edits disabled for these trials. The source is public. Claude usage and connected services may cost money. We reviewed these workflows without accessing live customer accounts.

## Plan the week

### 1. [Recover dropped tasks](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/productivity/skills/task-management/SKILL.md)

**productivity** · `task-management` · Use a copy of TASKS.md or paste a dated task list.

> Group tasks into due this week, blocked and unclear. Show the source line and missing owner for each. Preview changes here.

**Check** Check that a recurring task whose last occurrence closed is still on the list.

### 2. [Protect time for client work](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/capacity-plan/SKILL.md)

**operations** · `capacity-plan` · Bring available hours, commitments and task estimates.

> I have 24 hours this week. Reserve four for support. Fit client work into the remainder and list what has to move.

**Check** Check the total and include meetings.

### 3. [Send yourself a Friday report](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/status-report/SKILL.md)

**operations** · `status-report` · Supply last week’s plan, the actual results and unresolved risks.

> Draft a one-page weekly report. Show planned versus actual, a reason where documented and three decisions still needed.

**Check** Missing data must stay unknown.

### 4. [Prepare for a contractor](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/human-resources/skills/onboarding/SKILL.md)

**human-resources** · `onboarding` · Supply a start date, role and approved resources.

> Plan a first week for a part-time editor. List the owner, minimum access and first deliverable. Create no accounts.

**Check** Remove access that is unnecessary for the first assignment.

## Manage client work

### 5. [Prepare a discovery call](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/call-prep/SKILL.md)

**sales** · `call-prep` · Bring a meeting invite, last email and account notes. Live lookup needs calendar or sales access.

> Build a five-minute brief with the buyer’s stated problem, what we know, what is uncertain and three useful questions.

**Check** Check the attendees against the latest invite.

### 6. [Turn a call into a proposal](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/small-business/skills/proposal-builder/SKILL.md)

**small-business** · `proposal-builder` · Bring approved rates, a template and redacted notes. Work from uploaded copies.

> Draft scope, exclusions, fee calculation and acceptance criteria. Flag missing inputs. Do not request signatures or create invoices.

**Check** Recalculate fees and check the number of revisions.

### 7. [Find stale sales records](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/crm-hygiene-check/SKILL.md)

**sales** · `crm-hygiene-check` · Use read-only access to a test CRM. For a manual trial use an export with dates, stages and IDs.

> Check my open opportunities for missing next steps, past close dates and conflicting stages. List proposed corrections only.

**Check** Distinguish a blank field from one you could not access.

### 8. [Plan renewal conversations](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/renewal-radar/SKILL.md)

**sales** · `renewal-radar` · Use signed dates and renewal records or a read-only test CRM.

> List renewals in the next 45 days. Show notice deadlines separately and link each date to its source. Create nothing.

**Check** Verify notice terms against the current signed agreement.

## Handle support

### 9. [Prioritize a queue](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/customer-support/skills/ticket-triage/SKILL.md)

**customer-support** · `ticket-triage` · Bring five redacted tickets and your response policy.

> Rank these tickets by customer impact and urgency. State any missing fact that could change the order.

**Check** A quiet customer can still have a complete outage.

### 10. [Hand off a difficult issue](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/customer-support/skills/customer-escalation/SKILL.md)

**customer-support** · `customer-escalation` · Bring the timeline, reproduction steps and attempted fixes.

> Prepare an escalation with expected behavior, actual result, impact and one decision needed. Keep private notes separate.

**Check** Remove personal details and secrets from any log excerpt.

### 11. [Review customer complaints](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/small-business/skills/review-reputation/SKILL.md)

**small-business** · `review-reputation` · Use a small dated export of public reviews and support tickets.

> Group complaints by cause where supported. Quote one line per group and draft one reply for review. Publish nothing.

**Check** Check whether the same incident appears on several channels.

### 12. [Prepare a retention call](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/customer-health/SKILL.md)

**sales** · `customer-health` · Use account history, usage trends and open tickets. Restrict live sales access to one test account.

> Identify two reasons this account might leave and one sign it may stay. Cite the evidence and propose a neutral question.

**Check** Check for a seasonal pause before treating lower usage as churn.

## Check money and stock

### 13. [Catch a paid invoice](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/small-business/skills/invoice-chase/SKILL.md)

**small-business** · `invoice-chase` · Use the example above. The full workflow uses ledger and mail connections. Keep both disconnected for the trial.

> Match receipts to invoices first. List overdue balances and draft a reminder for each undisputed item. Do not queue or send mail.

**Check** Verify pending transfers and credits against the latest ledger.

### 14. [Repeat a monthly report](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/small-business/skills/report-builder/SKILL.md)

**small-business** · `report-builder` · Provide a CSV with transaction ID, date, net amount and currency.

> Define a monthly report grouped by currency. Show the formula, unique transaction count and refund treatment. Do not schedule it.

**Check** Check whether net amounts already include refunds.

### 15. [Spot a stock shortage](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/small-business/skills/inventory-planner/SKILL.md)

**small-business** · `inventory-planner` · Supply daily sales per item, current stock, incoming orders and supplier lead time.

> Which items might run out before the next delivery? Show the sales window and separate items with too little history. Place no orders.

**Check** Account for incoming shipments and out-of-stock days.

### 16. [Compare two subscriptions](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/vendor-review/SKILL.md)

**operations** · `vendor-review` · Provide the plan terms, active seats and actual usage.

> Compare annual cost at our current seat count. Include minimums and migration effort. Flag unknown renewal terms.

**Check** Check whether quoted rates are introductory.

## Make work repeatable

### 17. [Document a handoff](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/process-doc/SKILL.md)

**operations** · `process-doc` · Bring a checklist and one recent example.

> Write a repeatable procedure for handing over client files. Include inputs, owner, exceptions and evidence of completion.

**Check** Ask someone unfamiliar with the process to identify the first step.

### 18. [Find a bottleneck](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/process-optimization/SKILL.md)

**operations** · `process-optimization` · Use anonymized timestamps from five completed jobs.

> Separate waiting time from work time. Show the slowest step by median elapsed time and suggest one small experiment.

**Check** Check weekends and inconsistent time zones.

### 19. [Plan a tool switch](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/change-request/SKILL.md)

**operations** · `change-request` · Supply the current process, affected users and fallback option.

> Draft a change request for moving the booking form. Include a trial group, success measures and a rollback trigger. Change nothing.

**Check** Confirm the old form can still receive bookings during the test.

### 20. [Prepare for a failed import](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/operations/skills/runbook/SKILL.md)

**operations** · `runbook` · Provide known failure messages, a backup location and a recovery procedure.

> Write a runbook for a failed order import. Start with read-only checks. Define when to stop, who decides and how to verify recovery.

**Check** Test on a copy. Repeating a partial import can duplicate orders.
