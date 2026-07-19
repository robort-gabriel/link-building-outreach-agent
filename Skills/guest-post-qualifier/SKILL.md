---
name: guest-post-qualifier
description: Check each discovered website for real guest-posting or link-placement signals (write-for-us pages, contributor guidelines, existing external guest posts, resource-page link opportunities) and mark it qualified or not. This is stage 2 of the Link Building Outreach Agent pipeline, run after prospect-finder. Use when a prospects.md list already exists and the user wants it narrowed down to sites that plausibly accept outside content or links. Hands its output to the contact-finder skill. Never marks a site qualified without an actual signal found on that site.
metadata:
  author: robort.zo.computer
---

# Guest Post Qualifier

Narrows a raw prospect list down to sites that show a real, verifiable signal of accepting guest posts or external links, so outreach effort isn't wasted on sites with no opening for it. Free-only: uses `web_search`/`web_research`/`read_webpage` only, never a paid backlink or outreach-database API.

## Inputs

- `niche_or_topic` (required): must match the value used by `prospect-finder`, used to locate the run folder.
- `run_date` (optional, default today's date, `YYYY-MM-DD`).

## Workflow

### Step 1: Load the prospect list

Slugify `niche_or_topic` and read `Content/Link-Building/<niche-slug>/<run_date>/prospects.md`. If it's missing, stop and report that `prospect-finder` needs to run first for this niche. Do not guess at a prospect list.

### Step 2: Check each site for a real opportunity signal

For each candidate site, check its homepage and likely guidelines URLs (`/write-for-us`, `/contribute`, `/guest-post`, `/contact`, `/resources`) via `web_search`/`web_research`/`read_webpage`. Look for one or more of:

- An explicit "write for us" / contributor guidelines page.
- Existing guest-authored posts (bylines that aren't the site's regular staff).
- A public resource/links page that lists outside tools or articles (a resource-page link opportunity, not a guest post, but still a valid link-building target).
- A content/blog section that's clearly active (posts within the last ~6 months) even with no explicit guidelines, which is worth a direct pitch.

Classify each site as one of:

- **Qualified, guest post**: explicit guidelines or evidence of accepting guest authors.
- **Qualified, resource link**: no guest posting, but a live resource/links page worth pitching for a link addition.
- **Not qualified**: no evidence of either after a real check (dead blog, no contact path, guidelines explicitly say no outside contributors, etc).

Never mark a site qualified without an actual signal found on that specific site. A site merely being relevant to the niche is not enough; `prospect-finder` already established relevance.

### Step 3: Save the qualified list

Write `Content/Link-Building/<niche-slug>/<run_date>/qualified-prospects.md`:

```markdown
# Qualified Prospects: <Niche or Topic>

Generated: <run_date>
Source: prospects.md

## Results

| Website | URL | Qualification | Evidence | Guidelines/Resource URL |
|---|---|---|---|---|
| <site name> | <url> | Qualified - guest post \| Qualified - resource link \| Not qualified | <one-line evidence, or reason if not qualified> | <url found, or -> |
```

No extra spaces inside table separator rows. Downstream skills and the pipeline tracker parse these tables.

### Step 4: Log qualified sites to the pipeline

For every row marked **Qualified** (either type), append or update a row in `config/outreach-pipeline.md` with status `qualified`, the qualification type, and the run folder path. Do not log `Not qualified` sites to the pipeline. They stay only in `qualified-prospects.md` as a record of what was checked and ruled out.

### Step 5: Handoff

Report: how many sites were checked, how many qualified (split by type), and the output file path. Tell the user (or the orchestrating automation) to run `contact-finder` next on the qualified rows.

## Notes

Never fabricate a guidelines page, a byline, or a resource-page listing that wasn't actually found. If a site's guidelines explicitly prohibit the kind of outreach being planned (e.g. "no SEO link requests"), mark it not qualified and say why, rather than qualifying it anyway.
