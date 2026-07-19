# Link Building Outreach Agent: Automation Prompt

## Objective

For `{{NICHE_OR_TOPIC}}`, discover niche-relevant websites, qualify them for guest posts or resource links, find real contacts, draft personalized outreach, then check for replies and draft follow-ups for anyone overdue, by running the six project-local skills in sequence: `prospect-finder` -> `guest-post-qualifier` -> `contact-finder` -> `outreach-drafter` -> `response-tracker` -> `followup-scheduler`.

## Inputs

- `niche_or_topic` (required): `{{NICHE_OR_TOPIC}}`, a topic/niche to find link-building prospects in (e.g. "personal finance for freelancers").
- `target_url` (required): `{{TARGET_URL}}`, the page you want links to (should also be reflected in `config/link-profile.md`).
- `max_prospects` (optional, default 15): `{{MAX_PROSPECTS}}`
- `followup_after_days` (optional, default 7): `{{FOLLOWUP_AFTER_DAYS}}`
- `notify` (optional, default `none`): `none` | `email`. If `email`, email a summary to the user via `send_email_to_user` after saving everything.

## Steps

1. If `config/link-profile.md` still holds only the placeholder example, stop before drafting any outreach and tell the user to fill it in first. Do not generate generic drafts off placeholder text.
2. Run `prospect-finder` (`Skills/prospect-finder/SKILL.md`) for `niche_or_topic`, capped at `max_prospects`. Output: `Content/Link-Building/<slug>/<date>/prospects.md`.
3. Run `guest-post-qualifier` (`Skills/guest-post-qualifier/SKILL.md`) on that list. Output: `qualified-prospects.md`, plus `qualified` rows appended to `config/outreach-pipeline.md`.
4. Run `contact-finder` (`Skills/contact-finder/SKILL.md`) on the qualified rows. Output: `contacts.md`, pipeline rows updated to `contact-found`.
5. Run `outreach-drafter` (`Skills/outreach-drafter/SKILL.md`) on the contacted rows. Output: one draft per prospect under `outreach-drafts/`, pipeline rows updated to `drafted`.
6. Run `response-tracker` (`Skills/response-tracker/SKILL.md`) on any existing `sent` rows in the pipeline (from a previous run) to catch up on replies before scheduling follow-ups.
7. Run `followup-scheduler` (`Skills/followup-scheduler/SKILL.md`) using `followup_after_days` to draft follow-ups for anyone overdue. Output: `-followup.md` drafts, pipeline rows updated to `followup-drafted`.
8. Never fabricate a website, qualification signal, contact detail, or draft detail at any stage. Only report what search and the connected integrations actually returned.
9. Never send any drafted email or follow-up at any stage. Every draft is saved for the user's manual review and per-prospect approval.
10. If `notify` is `email`, email the user a summary: prospects found/qualified/contacted/drafted counts, and file paths. If `notify` is `none`, just report in chat.

## Outputs

Saved under `Content/Link-Building/<niche-slug>/<YYYY-MM-DD>/`:

- `prospects.md`
- `qualified-prospects.md`
- `contacts.md`
- `outreach-drafts/<site-slug>.md` (one per prospect)
- `outreach-drafts/<site-slug>-followup.md` (for anyone overdue)

Plus `config/outreach-pipeline.md` updated in place (the running CRM, not date-scoped), and a short chat/report summary: prospects found, qualified, contacted, drafted, and overdue-followed-up counts, plus the output folder path.

## Error handling

- If `niche_or_topic` or `target_url` is missing, stop and report that rather than guessing.
- If `config/link-profile.md` is still the placeholder, stop before drafting real outreach and ask the user to fill it in.
- If any stage's required input file is missing (e.g. `contact-finder` can't find `qualified-prospects.md`), stop and report which stage failed rather than guessing its contents.
- If research turns up fewer qualified prospects than expected, report what was actually found rather than inventing filler entries.
- Never call a paid backlink-database, SEO-tool, or contact-enrichment API at any stage, even if a prospect is hard to research without one. Report the limitation instead.
- Never send a drafted outreach or follow-up email during this automation, even if `notify` is set. `notify` only ever emails a summary of what was drafted.
