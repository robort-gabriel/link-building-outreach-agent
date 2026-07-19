---
name: response-tracker
description: Check for replies to already-sent outreach and update each prospect's status in the outreach pipeline tracker (replied, accepted, declined, or no response yet). Use when the user says they sent outreach emails and wants the pipeline updated, or asks to check for replies. Reads Gmail if it's connected for automatic matching; otherwise accepts the user's manual report of what came back. Never marks a prospect as replied without either a real matched email or the user's explicit statement.
metadata:
  author: robort.zo.computer
---

# Response Tracker

Keeps `config/outreach-pipeline.md` honest about what's actually happened after outreach was sent, so `followup-scheduler` knows who genuinely needs a nudge and who doesn't.

## Inputs

- `niche_or_topic` (optional): scope the check to one niche's rows; if omitted, check every row in `config/outreach-pipeline.md` with status `sent`.
- Manual reply reports (optional): the user can directly say e.g. "Example Corp said yes" or "no response from Acme Blog" instead of relying on Gmail matching.

## Workflow

### Step 1: Identify rows to check

Read `config/outreach-pipeline.md` and filter to rows with status `sent` (outreach was sent, no outcome logged yet), scoped to `niche_or_topic` if given.

### Step 2: Check for replies

- If Gmail is connected (check current capabilities before assuming), search for replies matching each prospect's contact email or the outreach subject line/thread, using the Gmail integration's search/list tools. Only use what's actually returned: a matched reply's snippet or a thread showing a response.
- If Gmail isn't connected, or a specific row isn't confidently matched, ask the user directly whether that prospect replied, rather than guessing from silence.
- If the user gives a manual reply report for a prospect (in this turn or a prior one), that always takes priority over an automatic match for that row.

Classify each checked row as one of: `replied` (a reply exists but outcome is unclear/neutral), `accepted` (they said yes to the post/link), `declined` (they said no), or leave as `sent` (no reply found yet, not old enough to flag).

### Step 3: Update the pipeline

Update each row's status in `config/outreach-pipeline.md` and set `Last Contact Date` to the reply date if one was found (leave it at the original send date if no reply). Never overwrite a row the user has already manually marked `sent`/`replied`/`accepted`/`declined`/`no response` themselves unless they explicitly ask for a re-check.

### Step 4: Report

Report a short summary: how many rows were checked, how many replied (split accepted/declined/neutral), and how many are still awaiting a reply. Tell the user (or the orchestrating automation) that `followup-scheduler` can be run next for the ones still awaiting a reply past the follow-up threshold.

## Notes

Never mark a prospect `replied`, `accepted`, or `declined` without either a real matched Gmail message or the user's explicit statement. An assumption based on elapsed time alone is `followup-scheduler`'s job (marking overdue, not marking replied), not this skill's.
