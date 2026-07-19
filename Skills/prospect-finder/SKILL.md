---
name: prospect-finder
description: Discover websites relevant to a niche or topic that are plausible link-building targets (blogs, publications, resource pages, roundups). This is stage 1 of the Link Building Outreach Agent pipeline. Use when the user wants a fresh list of niche-relevant websites to evaluate for guest posting or backlink outreach. Hands its output to the guest-post-qualifier skill. Never fabricates a website or its content. Only reports what search actually returned.
metadata:
  author: robort.zo.computer
---

# Prospect Finder

Turns a niche or topic into a raw list of candidate websites worth evaluating for link-building outreach. Free-only: uses `web_search`/`web_research` only, never a paid backlink-database or SEO-tool API (no Ahrefs, SEMrush, Moz, etc).

## Inputs

- `niche_or_topic` (required): the niche/topic to find relevant websites in (e.g. "personal finance for freelancers", "B2B SaaS marketing").
- `target_url` (required): the user's own site/page they eventually want links to, used only to judge topical relevance of prospects, never contacted at this stage.
- `max_prospects` (optional, default `15`): stop once this many distinct domains are found.
- `run_date` (optional, default today's date, `YYYY-MM-DD`).

## Workflow

### Step 1: Resolve the run folder

Slugify `niche_or_topic` (lowercase, hyphens, no special characters). Check `Content/Link-Building/<niche-slug>/<run_date>/`. If `prospects.md` already exists there and the user did not ask to force a re-run, tell them this niche was already discovered today and ask whether to re-run or move on to `guest-post-qualifier` on the existing list, rather than silently redoing the work.

### Step 2: Search for candidate sites

Run 3-5 differently-worded queries across `web_search` and `web_research` (use `category="company"` or plain queries as fits) to surface real, independent websites that publish content in the niche:

- `"<niche>" blog`, `"<niche>" "write for us"`, `"<niche>" resources`, `best "<niche>" blogs`, `"<niche>" roundup OR "resource page"`
- Prefer independent blogs, trade publications, and niche resource pages over major aggregators, forums, or the user's own competitors' homepages with no blog.
- For each distinct domain found, capture: site name, URL, a one-line description of what they publish, and why it looks relevant to `niche_or_topic`.

Stop once `max_prospects` distinct domains are captured or search signal runs out, whichever comes first.

### Step 3: Save the prospect list

Write `Content/Link-Building/<niche-slug>/<run_date>/prospects.md`:

```markdown
# Link Building Prospects: <Niche or Topic>

Generated: <run_date>
Target: <target_url>

## Candidates

| Website | URL | What they publish | Relevance |
|---|---|---|---|
| <site name> | <url> | <one-line description> | <one-line reason it fits the niche> |
```

No extra spaces inside table separator rows. Downstream skills and the pipeline tracker parse these tables.

### Step 4: Handoff

Report: the niche slug, how many candidate domains were found, and the output file path. Tell the user (or the orchestrating automation) to run `guest-post-qualifier` next on this `prospects.md`.

## Notes

Never fabricate a website, its content, or its relevance. Only list domains actually returned by search. If a search turns up fewer candidates than `max_prospects`, report the real count rather than inventing filler entries.
