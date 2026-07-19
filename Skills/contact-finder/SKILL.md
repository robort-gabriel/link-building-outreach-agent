---
name: contact-finder
description: Find a real contact path (email address, contact form, or social/DM handle) for each qualified link-building prospect. This is stage 3 of the Link Building Outreach Agent pipeline, run after guest-post-qualifier. Use when a qualified-prospects.md list already exists and the user wants outreach contact details for those sites. Hands its output to the outreach-drafter skill. Never invents an email address or handle that wasn't actually found published somewhere.
metadata:
  author: robort.zo.computer
---

# Contact Finder

Turns a qualified prospect list into an actionable contact path per site, so outreach drafts have somewhere real to go. Free-only: uses `web_search`/`web_research`/`read_webpage` only, never a paid contact-enrichment or people-search API.

## Inputs

- `niche_or_topic` (required): must match the value used by earlier stages, used to locate the run folder.
- `run_date` (optional, default today's date, `YYYY-MM-DD`).

## Workflow

### Step 1: Load the qualified list

Slugify `niche_or_topic` and read `Content/Link-Building/<niche-slug>/<run_date>/qualified-prospects.md`. If it's missing, stop and report that `guest-post-qualifier` needs to run first for this niche.

### Step 2: Find a real contact path per site

For each **Qualified** row, check the site's own guidelines/resource page (from `guest-post-qualifier`'s output), its `/contact` or `/about` page, and its team/author bio pages via `web_search`/`web_research`/`read_webpage`. In priority order, capture whichever is actually published:

1. A named editor's or contributor-coordinator's email address, if publicly listed.
2. A general contact/editorial email address (e.g. `editor@`, `hello@`, `contact@`).
3. A contact form URL (no email published, but a working form exists).
4. A public social handle explicitly used for pitches/DMs (only if no email or form exists).

Record which contact type was found and its source URL. If nothing is publicly published after a real check, mark the row `No contact found` rather than guessing a likely address pattern (e.g. never invent `firstname@domain.com` from a guess).

### Step 3: Save the contact list

Write `Content/Link-Building/<niche-slug>/<run_date>/contacts.md`:

```markdown
# Contacts: <Niche or Topic>

Generated: <run_date>
Source: qualified-prospects.md

## Results

| Website | Contact Type | Contact | Contact Name | Source URL |
|---|---|---|---|---|
| <site name> | Email \| Contact Form \| Social | <email, form URL, or handle> | <name, or -> | <url> |
```

No extra spaces inside table separator rows. Downstream skills and the pipeline tracker parse these tables.

### Step 4: Update the pipeline

For every row with a contact found, update that site's row in `config/outreach-pipeline.md`: set contact name/email/type and move status to `contact-found`. Rows marked `No contact found` stay at status `qualified` with a note, since outreach can't proceed without a real destination.

### Step 5: Handoff

Report: how many qualified sites got a real contact, how many didn't, and the output file path. Tell the user (or the orchestrating automation) to run `outreach-drafter` next on the rows with a contact found.

## Notes

Never invent an email address, contact name, or social handle that wasn't actually published somewhere findable. A guessed address pattern is not a real contact. Report `No contact found` instead, since sending to a guessed address risks bouncing or reaching the wrong person.
