# 20 AI skills for writers

[All collections](../) · [Find the evidence](#find-the-evidence) · [Draft for readers](#draft-for-readers) · [Explain a product](#explain-a-product) · [Write to one person](#write-to-one-person) · [Edit before publishing](#edit-before-publishing)

A reader says “I couldn’t find my invoice.” A draft says “Our billing system failed.” That second sentence adds a cause the reader never gave you. Try **3** to collect evidence, **6** to draft from it and **18** to check the edit.

## Start with one paragraph

**No setup.** Paste the quoted request from any entry into a chat, followed by the material listed above it. For the invoice example, ask “Which words in the draft go beyond what the reader reported? Give me a version I can support.” A fair edit is “One reader couldn’t find an invoice.”

**Use the full GitHub workflow.** Each title opens the exact skill instructions. In Claude Code, the bold label identifies the plugin. For example, to use **6**, enter these lines separately and reopen the session if necessary.

```text
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install marketing@knowledge-work-plugins
```

For other Anthropic role plugins, replace `marketing` with the bold label. For labels starting with `pm-`, use `/plugin marketplace add phuryn/pm-skills`, then `/plugin install pm-toolkit@pm-skills` or substitute the named PM plugin. For **5**, run `/plugin marketplace add anthropics/skills`, then `/plugin install example-skills@anthropic-agent-skills`. Describe the task in plain language. Some skills are selected automatically by their plugin.

**What you need.** Work with excerpts you may share. Live search, sales records and email require the appropriate authorized connection. If a connection is missing, paste the relevant excerpts for a manual first pass. The prompts are free. Paid assistant access or subscriptions may apply. We reviewed the source instructions and did not test the connectors. [Role plugins](https://github.com/anthropics/knowledge-work-plugins) · [PM Skills](https://github.com/phuryn/pm-skills)

## Find the evidence

### 1. [Turn a hunch into a search](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/enterprise-search/skills/search-strategy/SKILL.md)

**enterprise-search** · `search-strategy` · Bring one claim, the relevant dates and the places you can search.

> I think invoice complaints rose after the redesign. Give me three precise searches for support tickets and two searches for evidence against that theory.

**Check** Search for the old feature name too.

### 2. [Resolve conflicting sources](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/enterprise-search/skills/knowledge-synthesis/SKILL.md)

**enterprise-search** · `knowledge-synthesis` · Bring two dated documents and a question.

> These pages disagree about the free plan. Quote the relevant passage from each. Identify what changed, what is uncertain and who could confirm it.

**Check** A newer page may cover a different region or plan.

### 3. [Find a line worth quoting](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/customer-voice/SKILL.md)

**sales** · `customer-voice` · Supply anonymized interview excerpts with IDs or connect approved transcripts.

> Find the clearest exact sentence about missing invoices. Return the surrounding exchange, source ID and one contrary example.

**Check** Check permission before publishing a quote. Preserve its meaning.

### 4. [Pick a weekly story](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/enterprise-search/skills/digest/SKILL.md)

**enterprise-search** · `digest` · Use a week of dated notes or connect the sources you want covered.

> Group this week’s changes by who is affected. Give me three story ideas with dates, original sources and one unresolved point each.

**Check** A forwarded announcement and the original describe one event.

## Draft for readers

### 5. [Plan a useful guide](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/doc-coauthoring/SKILL.md)

**Anthropic Skills** · `doc-coauthoring` · Bring a rough outline and the intended reader’s starting point.

> Help me write a guide to switching invoicing tools. Ask what readers already know, then outline the steps and test the outline from a new reader’s perspective.

**Check** The first instruction should work on a fresh account.

### 6. [Write a newsletter opening](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/marketing/skills/draft-content/SKILL.md)

**marketing** · `draft-content` · Supply your reporting notes and a reader question.

> Write three openings under 45 words. Start one with the reader’s problem, one with a verified number and one with a concrete example. Skip any option lacking evidence.

**Check** Choose the opening the article actually answers.

### 7. [Adapt an article for another channel](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/marketing/skills/content-creation/SKILL.md)

**marketing** · `content-creation` · Supply the published article and its audience.

> Turn this article into a 70-word Note and a 30-second spoken introduction. Keep the strongest example and one limitation in each.

**Check** Read the spoken version aloud and time it.

### 8. [Explain why to subscribe](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/value-prop-statements/SKILL.md)

**pm-marketing-growth** · `value-prop-statements` · Bring three recent issues and the readers you serve.

> Write one sentence each for a signup page, welcome email and podcast outro. Name something a reader will learn from these issues.

**Check** Delete promises unsupported by the archive.

## Explain a product

### 9. [Fix a confusing error](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/design/skills/ux-copy/SKILL.md)

**design** · `ux-copy` · Supply the existing message, field rules and the recovery path.

> A customer uploaded a 12 MB file. The limit is 10 MB. Write an error under 90 characters with a useful next action.

**Check** Check the size limit and actual supported file types.

### 10. [Turn a ticket into a help page](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/customer-support/skills/kb-article/SKILL.md)

**customer-support** · `kb-article` · Use a resolved support conversation and the confirmed fix.

> Write a help article for a missing receipt. Include the symptom, steps, success check and when to contact support. Remove personal details.

**Check** Follow it once in a test account.

### 11. [Write a first-run tutorial](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/engineering/skills/documentation/SKILL.md)

**engineering** · `documentation` · Supply supported versions, setup commands and one known output.

> Create a quick start for a new user. Show exactly what to enter, what success looks like and how to recover from the most likely error.

**Check** Test from an empty folder with no saved settings.

### 12. [Name a recurring column](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-marketing-growth/skills/product-name/SKILL.md)

**pm-marketing-growth** · `product-name` · Bring the audience, three previous topics and naming constraints.

> Give me five short names for a Monday series about business tasks. Add a sample headline for each and flag easily confused names.

**Check** Check existing uses independently before adopting a name.

## Write to one person

### 13. [Send a useful recap](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/call-summary/SKILL.md)

**sales** · `call-summary` · Bring a transcript with speakers and dates.

> Draft a 100-word follow-up with decisions, owners and dates. Put disputed points in a separate private list. Keep the message unsent.

**Check** Verify that each named owner accepted the task.

### 14. [Answer an unhappy customer](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/customer-support/skills/draft-response/SKILL.md)

**customer-support** · `draft-response` · Supply a redacted complaint and approved policy.

> Draft a reply that acknowledges the specific problem and explains the next step. Flag missing facts separately. Promise no payment or deadline.

**Check** Compare the proposed action with the actual policy.

### 15. [Explain a delay](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/product-management/skills/stakeholder-update/SKILL.md)

**product-management** · `stakeholder-update` · Bring the old timeline, new evidence and decisions needed.

> Write a client update under 120 words. Explain what slipped, what remains usable and the one decision I need by Friday.

**Check** Label estimates clearly and remove internal notes.

### 16. [Write a one-page sales brief](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/create-an-asset/SKILL.md)

**sales** · `create-an-asset` · Bring approved examples, buyer priorities and an offer.

> Draft a one-page brief for this buyer. Match each priority to one supported capability. Leave out unverified outcome numbers.

**Check** Make sure every client name is approved for public use.

## Edit before publishing

### 17. [Catch changes in voice](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/marketing/skills/brand-review/SKILL.md)

**marketing** · `brand-review` · Provide two approved paragraphs and the new draft.

> Find five phrases that sound unlike the samples. Quote them and propose small replacements. Keep the anecdote intact.

**Check** Read the original and edit back to back.

### 18. [Catch a leap in logic](https://github.com/phuryn/pm-skills/blob/9af7bfd0bc47fdad43c2eaa7a43cd13918e7aaef/pm-toolkit/skills/grammar-check/SKILL.md)

**pm-toolkit** · `grammar-check` · Bring a draft and the source notes.

> Flag faulty reasoning, unclear references and grammar issues in separate groups. Suggest the smallest fix for each. Leave direct quotes intact.

**Check** Check that qualifications such as “may” survive the edit.

### 19. [Check numbers in an article](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/data/skills/validate-data/SKILL.md)

**data** · `validate-data` · Supply a short report and the source table.

> Recalculate each percentage in the draft. Show the numerator, denominator, time period and any result you cannot reproduce.

**Check** Distinguish percent changes from percentage point changes.

### 20. [Make a welcome series useful](https://github.com/anthropics/knowledge-work-plugins/blob/cda82fc853026cda5cfac488ea6d931cf5c89859/marketing/skills/email-sequence/SKILL.md)

**marketing** · `email-sequence` · Bring the signup promise and three working links.

> Draft three short emails over seven days. Give each one useful task, one link and a reason to skip it if the reader already finished.

**Check** Open every link and check the stop rule before scheduling.
