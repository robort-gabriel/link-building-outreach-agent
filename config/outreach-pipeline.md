# Outreach Pipeline

Lightweight local CRM, appended to and updated by every skill in this pipeline. One row per prospect. No extra spaces inside table separator rows.

| Date Added | Website | Niche | Qualification | Contact Name | Contact | Status | Last Contact Date | Files |
|---|---|---|---|---|---|---|---|---|
| 2026-01-01 | Example Blog | example-niche | Qualified - guest post | Jane Doe | jane@exampleblog.com | drafted | 2026-01-01 | Content/Link-Building/example-niche/2026-01-01/ |

Delete the example row above once real prospects have been logged. `Status` is one of:

- `qualified`, passed `guest-post-qualifier`, no contact found yet.
- `contact-found`, `contact-finder` found a real contact path.
- `drafted`, `outreach-drafter` wrote a draft, awaiting your review and send.
- `sent`, you manually sent the draft (update this by hand once you actually send it).
- `replied` / `accepted` / `declined`, set by `response-tracker` from a real matched reply or your explicit report.
- `followup-drafted`, `followup-scheduler` wrote a follow-up for a prospect that went quiet.

This project's skills only ever write `qualified`, `contact-found`, `drafted`, `replied`/`accepted`/`declined` (from a real signal), and `followup-drafted` automatically. You update `sent` by hand once you actually send a draft, since nothing in this pipeline sends email on its own.
