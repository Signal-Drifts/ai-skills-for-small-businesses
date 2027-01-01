# 20 AI workflows you can adapt

[All collections](../) · [Check business data](#check-business-data) · [Check media and support](#check-media-and-support) · [Route recurring requests](#route-recurring-requests) · [Prepare material for review](#prepare-material-for-review) · [Maintain a public project](#maintain-a-public-project)

Which task is worth automating? Start with one where you know the correct answer. For example, a sales export with a deliberately blank price should produce a warning. If the workflow silently fills in zero, you caught a problem before it reached your weekly report.

## Pick a starting point

**No code.** Copy a quoted brief below into your assistant with a tiny fictional sample. Ask for the proposed output in chat. This tests the decision you want to automate. It does not install a workflow.

**Local examples, 1 to 8.** Download [OpenAI Cookbook](https://github.com/openai/openai-cookbook) and install [uv](https://docs.astral.sh/uv/). Open the folder containing the linked guide. For cards marked **Local**, replace `SCRIPT` below with the whole command fragment on the card. The first run may download Python and packages. Use the supplied examples before live inputs.

```sh
uv run --no-env-file --python 3.14 --locked python SCRIPT
```

**Python examples, 9 to 16.** Use a separate checkout of the [OpenAI Agents SDK](https://github.com/openai/openai-agents-python). Start in its root, run `uv sync`, then use the command on the card. Most live examples require OPENAI_API_KEY in your environment and can incur charges. Inspect the code before running. The prompts describe business adaptations. Some sample programs have fixed inputs and require editing a local copy.

**GitHub examples, 17 to 20.** Use a disposable repo, GitHub CLI and `gh extension install github/gh-aw`. Follow [GitHub’s starter workflow](https://github.github.com/gh-aw/setup/quick-start/) for authentication and billing. The linked files target GitHub’s own repo. Borrow the instructions for one task, replace the paths, remove schedules and use a manual trigger. Review generated permissions and outputs before enabling Actions. Keep drafts private.

The source files were reviewed. We have not run these automations against your accounts. Keep secrets out of prompts. For every workflow, try a good input, a missing input and the same input twice. Decide who approves any external action.

## Check business data

### 1. [Catch missing prices](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/csv_insights_skill/README.md)

In `examples/csv_insights_skill` run `uv run --no-env-file --python 3.14 --locked python run.py --input assets/example.csv --outdir output`. Start with the bundled file, then try a CSV with a blank price.

> Report row count and missing values per column. List rows to review before totaling sales.

**Check** A blank price and a zero price must stay distinct.

### 2. [Explain an API cost jump](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/completions_usage_api/README.md)

Local. Use `report.py` with example data. The live mode requires organization admin access. Skip it for this trial.

> Compare yesterday’s usage and cost by project. Which line item changed most? Keep unattributed costs separate.

**Check** Compare like periods. A partial day distorts the result.

### 3. [Trace a promise to its speaker](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/audio/speaker_aware_meeting_intelligence/README.md)

Local. From the guide folder, open the `sample` subfolder. Use `brief.py --out outputs/demo`. Start with the included sample before processing any recording.

> List decisions and open commitments. Attach a timestamp and speaker to each one.

**Check** In the sample, look for S1 at 55.1 seconds in `outputs/demo/brief.json`. A speaker label alone does not establish a name.

### 4. [Route questionable product photos](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/decisions/product_content_review/README.md)

Local. Use `review.py` with the supplied catalog. Omit the live flag.

> Check each image against the approved color and pocket count. Route cropped photos to a person.

**Check** A hidden pocket is unknown. Do not mark it absent.

## Check media and support

### 5. [Check a transparent logo](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/multimodal/transparent_assets/README.md)

Local. Use `assets.py` and open the review page. Use the sample files before generating anything.

> Inspect each asset over dark and light backgrounds. Identify white fringes and clipped edges.

**Check** View the image at its actual display size too.

### 6. [Test ad artwork against a brief](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/evals/imagegen_evals/README.md)

Local. Use `-m unittest discover -s . -p test_image_evals.py -v`. The tests check the evaluation code. Live generation costs extra.

> Make a scorecard for headline spelling, required objects and layout. List which checks need human review.

**Check** Include a deliberately misspelled product name in the test set.

### 7. [Rehearse a delivery call](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/audio/sop_voice_workflows/README.md)

Open the linked delivery examples and compare the sample conversations with the written procedure. No live phone line needed for review.

> A caller changes the delivery address halfway through the conversation. Show which details need confirmation again.

**Check** Check that the final address supersedes the first one.

### 8. [Keep a batch within budget](https://github.com/openai/openai-cookbook/blob/4c2deae235de1f70db3f6bab52905deaa9a5dbeb/examples/parallel_requests/README.md)

From the Cookbook root, run `uv run --no-env-file --python 3.14 examples/parallel_requests/test_processor.py -v`. Start with the tests.

> Plan a batch of 30 descriptions with a per-minute limit. Track completed, retried and failed IDs separately.

**Check** A retry must not create a second final record.

## Route recurring requests

### 9. [Pause a follow-up](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/agent_patterns/scheduled_wait.py)

Run `uv run python examples/agent_patterns/scheduled_wait.py`. The supplied demo needs no API key.

> Pause my fictional reminder until Friday. If the customer answers earlier, cancel the pending reminder.

**Check** Simulate an early reply and the timer arriving together. Only one should resume work.

### 10. [Route bilingual inquiries](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/agent_patterns/routing.py)

Run `uv run python -m examples.agent_patterns.routing`. Try one English and one Spanish message.

> Send each inquiry to the appropriate language queue. Flag mixed-language cases for manual review.

**Check** Keep order IDs identical after the handoff.

### 11. [Separate questions from changes](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/customer_service/main.py)

Run `uv run python -m examples.customer_service.main`. The demo uses airline support. Try a fictional booking.

> Answer a seating question, then handle a change request separately. Ask for the missing booking details before making a change.

**Check** A request for information should never change a record.

### 12. [Add an approval step](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/agent_patterns/human_in_the_loop.py)

Run `uv run python -m examples.agent_patterns.human_in_the_loop`. Try rejecting the demo tool request before adapting it to email.

> Prepare a renewal reminder. Show recipient, subject and text. Wait for a decision. If rejected, save no outbound action.

**Check** The application must enforce the approval. Test the rejection path.

## Prepare material for review

### 13. [Create a research brief](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/research_bot/README.md)

Run `uv run python -m examples.research_bot.main`. Set a small search budget first. Web tools can add cost.

> Compare refund windows for two named tools using their help pages. Return dates, exceptions and source links.

**Check** Read the linked terms before repeating a claim.

### 14. [Translate one customer notice](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/agent_patterns/agents_as_tools.py)

Run `uv run python -m examples.agent_patterns.agents_as_tools`. Supply a short notice and a supported target language.

> Translate this maintenance notice into Spanish. Keep the date, URL, time zone and product name unchanged.

**Check** Compare every number with the original.

### 15. [Check an outline before drafting](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/agent_patterns/deterministic.py)

Run `uv run python -m examples.agent_patterns.deterministic`. The sample checks a story outline. Adapt its acceptance rule in a copy.

> Outline an onboarding article. Continue only if the outline covers setup, one example and troubleshooting.

**Check** Remove the setup section on purpose. The draft step should stop.

### 16. [Limit revision rounds](https://github.com/openai/openai-agents-python/blob/66f3ca382d1bcb97850aaf7fbb8ecd7627d01a87/examples/agent_patterns/llm_as_a_judge.py)

Run `uv run python -m examples.agent_patterns.llm_as_a_judge`. Review its story example before changing the rubric.

> Review this explainer for a clear opening, an example and a limitation. Allow two revisions, then show unresolved points.

**Check** A model score cannot establish that a factual claim is true.

## Maintain a public project

### 17. [Summarize a week of requests](https://github.com/github/gh-aw/blob/143f3d3818fd0ba68106ea746bee5bb64c3d910e/.github/workflows/weekly-issue-summary.md)

Start with one week of public issues, a cutoff time and the repo name.

> Group new, resolved and reopened reports. Link each issue and list three decisions for Monday.

**Check** Count a reopened issue once in the unresolved total.

### 18. [Review the public README](https://github.com/github/gh-aw/blob/143f3d3818fd0ba68106ea746bee5bb64c3d910e/.github/workflows/front-page-copy-guard.md)

Use a test change to your README. Limit the review to changed lines.

> Flag new claims about pricing, compatibility or performance. Quote the changed text and request evidence.

**Check** Insert an unsupported speed claim and check that it gets flagged.

### 19. [Keep product terminology consistent](https://github.com/github/gh-aw/blob/143f3d3818fd0ba68106ea746bee5bb64c3d910e/.github/workflows/glossary-maintainer.md)

Give the workflow a docs folder and an approved glossary. Request proposed edits only.

> Identify new terms in this update. Link their first use and draft a definition where the meaning is clear.

**Check** Keep similar product names separate.

### 20. [Draft a weekly product update](https://github.com/github/gh-aw/blob/143f3d3818fd0ba68106ea746bee5bb64c3d910e/.github/workflows/weekly-blog-post-writer.md)

Supply a dated release log and a draft destination in a sandbox. Disable automatic publishing.

> Write a short customer update using only changes shipped this week. Include links and any customer action needed.

**Check** Exclude open pull requests and changes behind an unreleased flag.
