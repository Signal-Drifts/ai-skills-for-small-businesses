# 20 ChatGPT skills for solo founders

[All collections](../) · [Listen to customers](#listen-to-customers) · [Choose a customer](#choose-a-customer) · [Test before building](#test-before-building) · [Ship a small change](#ship-a-small-change) · [Run the week](#run-the-week)

Five messages ask for a PDF export. Three ask for a payment receipt. Which would you build first?

Count the people. In the example below one customer wrote all five messages about PDFs. Three different customers asked for receipts. That changes the question for your next customer call.

**Start here.** Copy the short prompt and the eight fictional messages below into ChatGPT. You can try every prompt on this page in an ordinary chat. No installation, code, API key or connected account is needed for the text examples. Use made-up names and remove private details.

```text
Group these requests by problem. Show total messages, unique customers
and customer IDs for each group. Recommend one follow-up question.
A   Could I get a PDF export?
A   Following up on the PDF.
B   I paid but never got a receipt.
A   Any update on downloading a PDF?
C   Where is my payment receipt?
A   I still need that PDF.
D   Could you email my receipt?
A   Can you send the export as a PDF?
```

| Expected result | Messages | Customers | IDs |
| --- | ---: | ---: | --- |
| PDF export | 5 | 1 | A |
| Payment receipts | 3 | 3 | B, C, D |

One follow-up worth asking is “Where did you look for your receipt after paying?” You might have a delivery problem, a confusing label or a missing feature. The counts alone cannot tell you which.

## Save one as a skill

1. Pick a task below. **Bring** tells you what to paste. Copy its prompt into a new chat and add your material. Use the check before relying on the answer.
2. To repeat it, open **Reusable instructions**. In the GitHub file, select **Code** or **Raw** to see the text. In ChatGPT, open **Plugin Directory → Skills → Add → Create with editor**. Use the name and description at the top and the instructions below the second line of three dashes. Save and install if prompted. Alternatively, choose **Create with chat** and paste the instructions with “Make this a reusable skill.”
3. Start a new chat, ask for the skill by name and try the same input. Compare the counts or the supporting quotes with the original. If the Skills tab is missing, paste the instruction text directly above your prompt. A pasted prompt works for that conversation.

**Access and cost.** OpenAI lists native Skills for eligible Business, Enterprise, Healthcare and Edu workspaces. Settings and availability vary. The text here is free to use. Your plan and usage limits still apply. [Check OpenAI’s current setup guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

**About this collection.** Each entry links to a public [PM Skills](https://github.com/phuryn/pm-skills) workflow by Paweł Huryn. The short instructions and prompts here are our own versions for solo businesses. They use only your supplied text. We reviewed the source instructions. The examples are illustrative and have not been benchmarked in ChatGPT.

## Listen to customers

### 1. Count customers behind requests

**Bring** Feedback with a customer ID on each line.

> Group requests by the problem behind them. Count distinct customers and messages separately. Show the IDs, quote one line per problem and flag unclear requests.

**Check** One customer who writes three times still gets one vote.

[Reusable instructions](skills/request-count/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/analyze-feature-requests/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 2. Ask about a real purchase

**Bring** A product idea, a buyer and the decision you face.

> Write five questions for someone who recently bought a bookkeeping tool. Start with what happened the day they decided to switch. Ask about their old workaround and what they paid.

**Check** Cut any question the buyer can answer with a polite yes.

[Reusable instructions](skills/purchase-interview/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/interview-script/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 3. Find the reason someone switched

**Bring** One anonymized interview with speaker labels.

> Show what triggered the search, what the buyer tried and why they switched. Quote the buyer for each claim. Give me one question still unanswered.

**Check** A question from the interviewer can look like a customer claim.

[Reusable instructions](skills/switching-evidence/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/summarize-interview/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 4. Separate praise from problems

**Bring** Numbered product reviews or support comments.

> Tag each review by topic. For each topic show positive, negative and mixed reactions, with the review IDs and an example. Keep complaints about delivery separate from product quality.

**Check** Read a mixed review against both topic labels.

[Reusable instructions](skills/mixed-reviews/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-market-research/skills/sentiment-analysis/SKILL.md) · [Back to setup](#save-one-as-a-skill)

## Choose a customer

### 5. Spot who gets value fastest

**Bring** Three retained accounts, two cancellations and a definition of success.

> Compare retained and lost accounts. Which observable traits appeared before the first successful use? Show one counterexample and a question for my next sales call.

**Check** Five accounts can suggest a pattern. They cannot establish a market.

[Reusable instructions](skills/early-fit/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-go-to-market/skills/ideal-customer-profile/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 6. Pick a first audience

**Bring** Two buyer groups, how you can reach them and your weekly time limit.

> I can call five people this week. Compare these two groups on urgency, access and evidence of spending. Pick one and name the fact that could change your pick.

**Check** Count actual introductions you could request this week.

[Reusable instructions](skills/first-audience/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-go-to-market/skills/beachhead-segment/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 7. Find where new users stall

**Bring** A list of signup steps and notes from recent users.

> Map first visit through first successful export. At each step list what the user tried, the evidence of friction and one change I could test. Label guesses.

**Check** An event log shows where people left. It rarely explains why.

[Reusable instructions](skills/signup-friction/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-market-research/skills/customer-journey-map/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 8. Explain why a buyer pays

**Bring** A buyer quote, current workaround and features you can prove.

> Write two one-sentence offers using this buyer’s language. For each, name the job, the current workaround and the evidence for the benefit. Leave out unsupported savings.

**Check** Check that the offer describes something available today.

[Reusable instructions](skills/buyer-promise/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-strategy/skills/value-proposition/SKILL.md) · [Back to setup](#save-one-as-a-skill)

## Test before building

### 9. Find what could sink an idea

**Bring** A one-paragraph business idea and how you plan to sell it.

> List what must be true for this paid newsletter to work. Cover demand, distribution, delivery and price. State one observation that would disprove each assumption.

**Check** Make each assumption specific enough to be wrong.

[Reusable instructions](skills/idea-assumptions/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/identify-assumptions-new/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 10. Decide what to test first

**Bring** A list of assumptions and the evidence behind each.

> Rank these assumptions by damage if wrong and uncertainty. Choose one I can check this Friday. Explain why the runner-up can wait.

**Check** A confident guess is still weak evidence.

[Reusable instructions](skills/risk-first/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/prioritize-assumptions/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 11. Design a small demand test

**Bring** One risky assumption, a budget and a deadline.

> Give me three ways to test demand for a bookkeeping workshop before I record it. I have two hours and $25. For each test define a measurable action and a stop rule.

**Check** A click and a paid reservation measure different things.

[Reusable instructions](skills/small-demand-test/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/brainstorm-experiments-new/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 12. Fix a leading survey

**Bring** A decision, target audience and any draft questions.

> Rewrite my survey in five questions. Ask about the last time the problem occurred, include a way to say it never happened and explain what decision each answer informs.

**Check** Split any question that asks about two things at once.

[Reusable instructions](skills/neutral-survey/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-market-research/skills/survey-design/SKILL.md) · [Back to setup](#save-one-as-a-skill)

## Ship a small change

### 13. Choose a week of work

**Bring** A backlog, time estimates and one outcome.

> I have eight hours. Choose a set of tasks that helps customers finish their first export. Show the total time, dependencies and what you left out.

**Check** Add the hours yourself, including testing time.

[Reusable instructions](skills/weekly-scope/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-product-discovery/skills/prioritize-features/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 14. Rehearse a failed launch

**Bring** Launch checklist, deadlines and named owners.

> Imagine the workshop opened yesterday and nobody could join. Work backward to three plausible causes. Give each an early warning, a check and a backup plan.

**Check** Run one check while there is still time to fix it.

[Reusable instructions](skills/launch-rehearsal/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/pre-mortem/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 15. Check the awkward cases

**Bring** A short feature description with its rules.

> Write a test table for my booking form. Include a valid booking, a full class, a double click and a lost connection. Show input, expected result and evidence to capture.

**Check** Call out any expected behavior the rules leave open.

[Reusable instructions](skills/acceptance-cases/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/test-scenarios/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 16. Explain what changed

**Bring** A list of shipped fixes and any remaining limitations.

> Write a 75-word update for paying customers. Lead with what they can now do. Mention any action they need to take and one remaining limitation.

**Check** Match each claim to a shipped change.

[Reusable instructions](skills/buyer-release/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/release-notes/SKILL.md) · [Back to setup](#save-one-as-a-skill)

## Run the week

### 17. Recover promises from a call

**Bring** A transcript with speaker names or aliases.

> List decisions, promises and open questions separately. For each promise show the owner, exact supporting words and due date. Mark anything missing as unassigned or undated.

**Check** “We could” is a suggestion. Look for an actual commitment.

[Reusable instructions](skills/call-commitments/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/summarize-meeting/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 18. Find recurring unpaid work

**Bring** Last week’s plan and actual time log.

> Which tasks took longer than planned? Group the extra hours by cause, show what is unknown and choose one change I can try next week.

**Check** Check for overlapping time entries before adding hours.

[Reusable instructions](skills/weekly-retro/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/retro/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 19. Pick a useful weekly measure

**Bring** How customers use the product and what data you collect.

> For my invoicing app, compare accounts created with businesses that sent a first invoice. Recommend one weekly measure. Define what counts, what to exclude and a way it could mislead me.

**Check** Count a business once if that is your chosen unit.

[Reusable instructions](skills/weekly-value/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/north-star-metric/SKILL.md) · [Back to setup](#save-one-as-a-skill)

### 20. Set a goal you can check

**Bring** One objective, a baseline and time available.

> Turn this goal into two measurable results for the next month. Show the baseline, target, deadline and where I will find each number. Flag missing data.

**Check** Publishing four posts is an activity. What should readers do as a result?

[Reusable instructions](skills/one-owner-goal/SKILL.md) · [Original GitHub skill](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-execution/skills/brainstorm-okrs/SKILL.md) · [Back to setup](#save-one-as-a-skill)
