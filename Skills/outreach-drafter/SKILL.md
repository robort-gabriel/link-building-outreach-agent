---
name: outreach-drafter
description: Draft a personalized outreach email per qualified, contacted prospect, referencing real detail from their site and the user's own value proposition. This is stage 4 of the Link Building Outreach Agent pipeline, run after contact-finder. Use when a contacts.md list already exists and the user wants ready-to-review outreach drafts written. Never sends anything on its own, always produces a draft for manual review and approval.
metadata:
  author: robort.zo.computer
---

# Outreach Drafter

Turns a contacted, qualified prospect into a specific, personalized outreach draft matched to how they were qualified (guest post vs. resource link), never a generic templated blast. Draft only, never sends an email or message on its own.

## Inputs

- `niche_or_topic` (required): must match the value used by earlier stages, used to locate the run folder.
- `run_date` (optional, default today's date, `YYYY-MM-DD`).

## Workflow

### Step 1: Load context

Read `Content/Link-Building/<niche-slug>/<run_date>/qualified-prospects.md` and `contacts.md`. Read `config/link-profile.md` for the user's target URL, value proposition, and sender signature. If `link-profile.md` still holds only the placeholder example, tell the user their profile hasn't been configured yet and pause. Drafts personalized off placeholder text would be generic and unusable, so don't generate them until real profile info is provided (or the user explicitly says to proceed with a generic placeholder for testing).

If either input file is missing, stop and report that `contact-finder` needs to run first for this prospect.

### Step 2: Match the pitch to the qualification type

- **Qualified, guest post**: pitch a specific article idea relevant to that site's actual content (reference a real post/category from their site), briefly note the writer's relevant expertise from `link-profile.md`, and ask about their contributor process.
- **Qualified, resource link**: point to the specific resource/links page found, briefly explain why `target_url` is a genuine fit for that page (not just "please add my link"), and ask for the addition directly.

Reference at least one concrete, real detail about the recipient's site (a specific post title, page name, or stated audience), never a generic "I love your blog" line. If research turned up little concrete detail, write a shorter, more direct pitch rather than fabricating specifics to sound personalized.

### Step 3: Draft the email

Write one file per prospect: `Content/Link-Building/<niche-slug>/<run_date>/outreach-drafts/<site-slug>.md`:

```markdown
# Outreach Draft: <Site Name>

To: <contact name, or "Editorial team">
Contact: <email or contact form URL>
Pitch type: Guest post | Resource link
Drafted: <run_date>

## Subject

<subject line>

## Body

<the drafted email, plain text, no markdown formatting inside the body, signed with the sender name/signature from link-profile.md>
```

### Step 4: Update the pipeline

Update each site's row in `config/outreach-pipeline.md`: set status to `drafted` and confirm the file path column includes the draft's path. Never change the qualification type or contact info set by earlier stages. This skill only adds the draft and updates status.

### Step 5: Handoff and approval

Report: how many drafts were written and the folder path. Show at least one full drafted subject and body in chat as a sample. **Never send any of these emails or messages on your own.** Always wait for the user's explicit per-prospect (or per-batch, if they say so) approval before sending, even if a past batch's send was already approved. Sending is always a separate, manual step the user takes themselves (or explicitly asks you to take via a connected email integration, in which case the standard send-approval rule still applies in full: show the full content and wait for "send it"/"go ahead" before it goes out).

## Notes

This skill only ever writes a `drafted` status to the pipeline. Status changes like `sent`, `replied`, `no response`, or `declined` are set by `response-tracker`/`followup-scheduler` or by the user directly, not inferred or guessed here.
