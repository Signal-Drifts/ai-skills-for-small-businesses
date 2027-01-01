# 20 Codex skills for a small product team

[All collections](../) · [Plan the work](#plan-the-work) · [Build and inspect](#build-and-inspect) · [Diagnose a problem](#diagnose-a-problem) · [Read business data](#read-business-data) · [Review and hand off](#review-and-hand-off)

Your signup form looks fine. What happens if a customer double-clicks Submit on a slow connection? Start with **7** to reproduce the problem. Use **4** to capture it in a test and **20** to check the fix.

## Set up once

1. Use Codex in a copy of your project. If you have no code yet, try **1** with “Two customers asked to reuse last month’s quote. I have one afternoon.” Save your work first. You will need the project’s normal development setup to run tests. For planning, a one-page description is enough.
2. In the Codex command line, enter `/plugins`. Find the plugin named in bold on the card, review its permissions and install it from a trusted marketplace. Start a new session. Alternatively, use the desktop Plugins tab. Some plugins require an account connection.
3. Type `$` and select the listed skill if available. Paste the prompt after its name. Each heading opens the exact source file. If your workspace lacks the plugin, start with the prompt and supplied material. A prompt alone cannot connect an unavailable service.
4. Ask for a diff and test output. Review changes locally before committing anything. Use a test account and keep real mail, payments and deployments disabled.

**Cost and scope.** The linked examples are public. Codex usage, APIs and connected products may cost money. These are documentation reviews. We did not install each plugin or test private integrations. [OpenAI plugin guide](https://learn.chatgpt.com/docs/plugins) · [Skill guide](https://learn.chatgpt.com/docs/build-skills) · [Source collection](https://github.com/openai/plugins)

## Plan the work

### 1. [Cut a feature down to size](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/superpowers/skills/brainstorming/SKILL.md)

**superpowers** · Select `brainstorming`. Bring a customer complaint and one constraint.

> A buyer wants saved quotes. Ask what they need to reuse. Compare a duplicate button with a template library. Stop at a decision.

**Check** Can the smaller option handle the original complaint?

### 2. [Turn a brief into tasks](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/notion/skills/notion-spec-to-implementation/SKILL.md)

**notion** · Select `notion-spec-to-implementation`. Connect a test Notion workspace and select one spec.

> Read this brief. Draft three milestones here with dependencies, unanswered questions and acceptance criteria. Leave Notion unchanged.

**Check** Find a matching sentence in the spec for each requirement.

### 3. [Plan a reversible change](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/superpowers/skills/writing-plans/SKILL.md)

**superpowers** · Select `writing-plans`. Open a repo with a working test command.

> Plan an optional company field on checkout. Name affected files, a test per step and how to undo it. Wait before editing.

**Check** Does the plan cover saved orders without that field?

### 4. [Reproduce a double charge safely](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/superpowers/skills/test-driven-development/SKILL.md)

**superpowers** · Select `test-driven-development`. Use mock payments and the existing test runner.

> Write a failing test for two quick clicks on Pay. Show the failure, make the smallest fix and rerun the test. No live requests.

**Check** Confirm the fake provider received one request and a later retry still works.

## Build and inspect

### 5. [Implement one approved screen](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/figma/skills/figma-design-to-code/SKILL.md)

**figma** · Select `figma-design-to-code`. Connect Figma. Supply a frame link and the component library.

> Build only the pricing card in this frame. Reuse our buttons and text styles. Show a narrow and a wide preview.

**Check** Compare font sizes and spacing against the selected frame.

### 6. [Prototype a booking page](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/build-web-apps/skills/frontend-app-builder/SKILL.md)

**build-web-apps** · Select `frontend-app-builder`. Open a sandbox project with three fake appointment times.

> Make a one-page time picker with clear time zones, unavailable slots and a confirmation screen. Store nothing.

**Check** Try it by keyboard without a mouse.

### 7. [Check a broken signup](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/build-web-apps/skills/frontend-testing-debugging/SKILL.md)

**build-web-apps** · Select `frontend-testing-debugging`. Start the local app and enable the plugin’s browser tools.

> Use fake data on my local form. Try a blank email, a malformed email and a rapid double submit. Record the result of each.

**Check** Verify the last case created one test record.

### 8. [Make a chart readable](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/build-web-data-visualization/skills/accessibility-and-inclusive-visualization/SKILL.md)

**build-web-data-visualization** · Select `accessibility-and-inclusive-visualization`. Supply a chart and its underlying values.

> Review this sales chart at phone width. Suggest direct labels, a text summary and an alternative to color for refunds.

**Check** Can you distinguish both series in grayscale?

## Diagnose a problem

### 9. [Track down a missing discount](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/superpowers/skills/systematic-debugging/SKILL.md)

**superpowers** · Select `systematic-debugging`. Bring one working basket and one failing basket.

> Trace the discount from input to total. Show the first step where the two cases diverge before suggesting a change.

**Check** Use the same currency, tax basis and rounding for both.

### 10. [Find what delays a page](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/cloudflare/skills/web-perf/SKILL.md)

**cloudflare** · Select `web-perf`. Enable Chrome DevTools MCP and open a staging URL.

> Measure the first visit to this landing page. Identify the largest visible element, its load time and one change to test.

**Check** Run again with the same cache and network settings.

### 11. [Read a production error](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/sentry/skills/sentry/SKILL.md)

**sentry** · Select `sentry`. Configure the plugin’s SENTRY_AUTH_TOKEN privately with read access. Select the project.

> Summarize the newest checkout error by release and affected users. Omit identifiers and raw event data.

**Check** One customer can generate hundreds of events.

### 12. [Review a slow report](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/supabase/skills/supabase-postgres-best-practices/SKILL.md)

**supabase** · Select `supabase-postgres-best-practices`. Supply the query, anonymized schema and an existing query plan.

> Explain the biggest cost in this report. Suggest one change and describe how to compare it on a copy. Execute nothing.

**Check** Check whether the new plan returns identical rows, including null values.

## Read business data

### 13. [Check a messy sales export](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/data-analytics/skills/analyze-data-quality/SKILL.md)

**data-analytics** · Select `analyze-data-quality`. Open a small CSV with order IDs and refunds.

> Count missing values, repeated IDs and currencies. Show examples where two rows might be valid line items. Do not delete records.

**Check** Reconcile row counts before deduplicating anything.

### 14. [Check a spreadsheet formula](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/google-drive/skills/google-sheets/SKILL.md)

**google-drive** · Select `google-sheets`. Connect Google Drive and share a test sheet with the plugin.

> Read B2 through F12 only. Find formulas that exclude the final week. Show the cell, current range and proposed range. Make no edits.

**Check** Manually sum one affected column.

### 15. [Build a one-screen report](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/data-analytics/skills/build-dashboard/SKILL.md)

**data-analytics** · Select `build-dashboard`. Supply a clean sample CSV and the definition of a sale.

> Build a local dashboard with gross sales, refunds and net sales by week. Show the date range and missing weeks.

**Check** Compare a week with a refund against the raw file.

### 16. [Explain a weekly change](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/data-analytics/skills/kpi-reporting/SKILL.md)

**data-analytics** · Select `kpi-reporting`. Bring two equal reporting periods and event definitions.

> Write a five-line update on paid conversions. Show counts, denominators and percentage point change before discussing likely causes.

**Check** Remove any causal claim the data cannot establish.

## Review and hand off

### 17. [Isolate a risky experiment](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/superpowers/skills/using-git-worktrees/SKILL.md)

**superpowers** · Select `using-git-worktrees`. Use Git in a repository with a known baseline.

> Prepare a separate worktree for a pricing-page experiment. Show its path, branch and base revision. Keep my current files intact.

**Check** Check the original folder still contains your unfinished changes.

### 18. [Review a Cloudflare Worker](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/cloudflare/skills/workers-best-practices/SKILL.md)

**cloudflare** · Select `workers-best-practices`. Open the Worker and its configuration with secret values removed.

> Inspect the request handler for missing timeouts, error responses and configuration issues. Show file references. Do not deploy.

**Check** Rehearse an upstream timeout in a test environment.

### 19. [Preserve a product decision](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/notion/skills/notion-knowledge-capture/SKILL.md)

**notion** · Select `notion-knowledge-capture`. Connect a test Notion workspace and supply an approved decision.

> Draft a decision record here with alternatives, owner, evidence and a review date. Mark missing details. Wait before saving.

**Check** Distinguish the chosen option from ideas discussed.

### 20. [Check a fix before release](https://github.com/openai/plugins/blob/e9ae26d8afef9899c8e7cf6b3d50b1755d337cf3/plugins/superpowers/skills/verification-before-completion/SKILL.md)

**superpowers** · Select `verification-before-completion`. Supply the original bug report and local test commands.

> Rerun the exact failing case and the full relevant suite. Show current exit codes, skipped tests and anything still unverified.

**Check** A green unit test alone cannot establish that the browser flow works.
