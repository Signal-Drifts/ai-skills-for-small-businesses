# 20 Claude Code Skills for Small Businesses

[All collections](../) · [Research](#research) · [Writing](#writing) · [Launch](#launch) · [Client work](#client-work) · [Operations](#operations)

**Where to start**
If you have ten customer emails and no idea what to build next, try **1**. If people visit your site but leave before signing up, pair **6** with **11**. If Friday disappears into paperwork, start with **17**.

## Try one skill

1. Open a skill below. Review its `SKILL.md`, scripts, dependencies and license. Download the author's repository and copy just the reviewed skill folder into a test project's `.claude/skills/` directory. Keep its supporting files together.
2. For example, check that `.claude/skills/copy-editing/SKILL.md` exists. Open Claude Code in that project and enter `/copy-editing` followed by the prompt in row 7 and a sample paragraph.
3. Replace sample inputs with redacted copies. Review proposed changes before allowing file edits, network access or external actions. See the [Claude Code skills guide](https://code.claude.com/docs/en/skills) for setup options.

**Selection and costs**
We reviewed the published instructions for 20 skills from three collections. We prioritized recurring small business tasks, distinct outputs and results you can check yourself. The numbers are for navigation. These are documentation-based picks without hands-on performance testing. The linked instructions are publicly readable. Claude Code usage may cost money. The examples assume you supply the inputs. Live research may need web access or paid data, document tools may require local packages, and browser testing requires Playwright.


## Research

| # | Task and source | Prompt to try | What to check |
| --- | --- | --- | --- |
| 1 | **Find recurring pain points** [`customer-research`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/customer-research) | Group these ten emails by problem. Quote one line per group and count unique customers. | One vocal customer can skew the count. |
| 2 | **Compare alternatives** [`competitor-profiling`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/competitor-profiling) | Compare these three dated pricing pages for a team of one. Flag limits on exports. | Check billing periods and add-ons. |
| 3 | **Scope a service** [`offers`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/offers) | Turn my consulting notes into a fixed-scope audit with deliverables and exclusions. | Remove commitments you cannot fulfill alone. |
| 4 | **Choose a pricing model** [`pricing`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/pricing) | Compare flat and per-project fees at two, five and ten projects a month using my rates. | Check the arithmetic and assumptions. |

## Writing

| # | Task and source | Prompt to try | What to check |
| --- | --- | --- | --- |
| 5 | **Pick the next post** [`content-strategy`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/content-strategy) | Rank five newsletter topics using these reader questions. Show which question inspired each. | Separate reader demand from speculation. |
| 6 | **Explain the product** [`copywriting`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting) | Write three homepage openings for a freelance designer using only my portfolio notes. | Reject invented client results. |
| 7 | **Tighten a draft** [`copy-editing`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copy-editing) | Cut this paragraph by a quarter. Preserve the anecdote and explain each cut. | Read it aloud for changes in voice. |
| 8 | **Welcome new subscribers** [`emails`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/emails) | Draft three welcome emails over seven days. Give each one a single next step. | Verify links and delivery timing. |

## Launch

| # | Task and source | Prompt to try | What to check |
| --- | --- | --- | --- |
| 9 | **Plan a release** [`launch`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/launch) | Build a seven-day launch plan for my template store with one hour per day. | Time the longest task. |
| 10 | **Diagnose search issues** [`seo-audit`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit) | Review this exported homepage HTML for indexing issues. Separate findings from checks needing live access. | Confirm indexing in Search Console. |
| 11 | **Test a signup form** [`webapp-testing`](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) | Use Playwright on my local demo to test blank and invalid emails. Capture the errors. | Use isolated test data and disable real email. |
| 12 | **Understand cancellations** [`churn-prevention`](https://github.com/coreyhaines31/marketingskills/tree/main/skills/churn-prevention) | Group these exit responses by cause and suggest one experiment per cause. | Check the original comments for mixed reasons. |

## Client work

| # | Task and source | Prompt to try | What to check |
| --- | --- | --- | --- |
| 13 | **Improve discovery calls** [`meeting-insights-analyzer`](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/meeting-insights-analyzer) | Find three moments in this anonymized transcript where I interrupted. Suggest a follow-up question for each. | Check speaker labels and timestamps. |
| 14 | **Prepare a proposal** [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | Create a Word proposal from this approved scope and fee sheet. Flag missing dates. | Compare every fee with the original. |
| 15 | **Present progress** [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | Turn this progress report into five slides ending with a decision for the client. | Inspect the rendered slides for clipped text. |
| 16 | **Extract a table** [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | Extract the quantities from this sample supplier PDF and include page numbers. | Spot-check decimal places against the PDF. |

## Operations

| # | Task and source | Prompt to try | What to check |
| --- | --- | --- | --- |
| 17 | **Sort receipts** [`invoice-organizer`](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/invoice-organizer) | Propose filenames for these receipt copies using date, vendor and amount. Preview only. | Flag duplicate receipts and ambiguous dates. |
| 18 | **Clean up project folders** [`file-organizer`](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer) | Map these sample files to client folders. List uncertain matches separately. Move nothing. | Check for name collisions. |
| 19 | **Track monthly income** [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | Build a workbook from this sales CSV with monthly totals and a separate refund column. | Reconcile one month against the export. |
| 20 | **Reuse a weekly routine** [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Turn my weekly reporting checklist into a skill. Add two test cases, including missing sales data. | Make sure missing figures stay unknown. |
