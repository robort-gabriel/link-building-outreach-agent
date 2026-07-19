---
name: followup-scheduler
description: Identify prospects whose outreach has gone unanswered past a follow-up threshold and draft a brief follow-up email for each. This is the final stage of the Link Building Outreach Agent pipeline, normally run after response-tracker. Use when the user wants to know who's overdue for a nudge, or asks to draft follow-ups. Never sends anything on its own, and never follows up with a prospect who already replied, accepted, or declined.
metadata:
  author: robort.zo.computer
---

# Follow-up Scheduler

Finds prospects that went quiet after outreach and drafts a short, specific follow-up, so nothing falls through the cracks without turning into spam. Draft only, never sends an email or message on its own.

## Inputs

- `niche_or_topic` (optional): scope to one niche's rows; if omitted, check every eligible row in `config/outreach-pipeline.md`.
- `followup_after_days` (optional, default `7`): how many days after the original send date, with no reply logged, before a prospect is due for a follow-up.
- `run_date` (optional, default today's date, `YYYY-MM-DD`).

## Workflow

### Step 1: Find overdue rows

Read `config/outreach-pipeline.md`. A row is eligible for a follow-up if: status is `sent` (never `replied`, `accepted`, or `declined`), and `Last Contact Date` is at least `followup_after_days` days before `run_date`. Run `response-tracker` first (or tell the user to) if any `sent` rows haven't been checked for replies recently. Never follow up with someone who actually already replied, because the pipeline was stale.

If a row has already received one follow-up (status `followup-drafted` or later, tracked via the Files column noting a `-followup` draft), only draft a second follow-up if the user explicitly asks for it. Don't auto-escalate follow-up count on your own.

### Step 2: Draft the follow-up

For each eligible row, read the original outreach draft referenced in its Files column. Write a short, polite follow-up that references the original pitch briefly (don't repeat the whole pitch) and adds no new pressure tactics, one nudge, not a guilt trip.

Write `Content/Link-Building/<niche-slug>/<run_date>/outreach-drafts/<site-slug>-followup.md`:

```markdown
# Follow-up Draft: <Site Name>

To: <contact name, or "Editorial team">
Contact: <email or contact form URL>
Original outreach: <path to original draft>
Days since original: <n>
Drafted: <run_date>

## Subject

<subject line, typically "Re: <original subject>">

## Body

<the drafted follow-up, plain text, no markdown formatting inside the body, signed with the sender name/signature from link-profile.md>
```

### Step 3: Update the pipeline

Update each followed-up row's status in `config/outreach-pipeline.md` to `followup-drafted` and add the follow-up draft's path to the Files column, keeping the original draft path too rather than overwriting it.

### Step 4: Handoff and approval

Report: how many prospects were overdue, how many follow-up drafts were written, and the folder path. Show at least one full drafted subject and body in chat as a sample. **Never send any of these follow-ups on your own.** Always wait for the user's explicit per-prospect (or per-batch) approval before sending, even if a past batch's send was already approved.

## Notes

Never follow up with a prospect whose row is already `replied`, `accepted`, or `declined`. Re-run `response-tracker` first if there's any doubt the pipeline is current. Never invent a second or third follow-up cadence beyond what the user explicitly asks for; this skill's default is exactly one follow-up per overdue prospect.
