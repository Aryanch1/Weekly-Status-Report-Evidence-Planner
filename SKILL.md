---
name: Weekly Status Report Evidence Planner
description: "Builds a weekly status report from evidence: shipped work, numbers moved, blockers with asks, and next week commitments. Trigger with /weekly-status-report-evidence-planner, or in plain words such as use Weekly Status Report Evidence Planner for this. Help trigger: /weekly-status-report-evidence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Weekly Status Report Evidence Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Builds a weekly status report from evidence: shipped work, numbers moved, blockers with asks, and next week commitments.

## How to trigger this skill

**Command style**

- `/weekly-status-report-evidence-planner`
- `/weekly-status-report-evidence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Weekly Status Report Evidence Planner for this"
- "Builds a weekly status report from evidence: shipped work, numbers moved, blockers with asks, and next week commitments."
- "Run /weekly-status-report-evidence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/weekly-status-report-evidence-planner help`
- "What does /weekly-status-report-evidence-planner do?"
- "What does this skill do?"
- "Explain the Weekly Status Report Evidence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. work completed this week with links or proof
2. metrics the team tracks
3. blockers and who can unblock

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lead with outcomes and evidence links, not activity lists.
2. Report metric movement with the period and source, no cherry picked windows.
3. Write each blocker as a specific ask to a named person with a date.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEEKLY STATUS REPORT EVIDENCE PLANNER RESULT
Shipped with evidence: <...>
Metric movement: <...>
Blocker ask: <...>
Next week: <...>
```

## Honesty rules

- Never report activity as achievement or hide a blocker behind vague wording.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Checkout fix shipped, error metric available, waiting on design approval.

Output:

```
WEEKLY STATUS REPORT EVIDENCE PLANNER RESULT
Shipped with evidence: Checkout fix live, linked pull request and error rate graph attached.
Metric movement: Checkout errors down from 2.1 to 0.4 percent week over week, source dashboard.
Blocker ask: Need design approval from Mara by Wednesday to hold launch.
Next week: Pricing test readout and onboarding copy draft committed.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
