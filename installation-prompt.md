# Link Building Outreach Agent: Installation Prompt

Paste everything below the line into a **new Zo chat** and send it. It's self-contained, the AI reading it has no memory of how this project was built, so it spells out every step. Swap the repo URL first if you're installing from a fork.

---

Fetch and install the "Link Building Outreach Agent" Zo automation from this public GitHub repo:

`https://github.com/robort-gabriel/link-building-outreach-agent`

Do the following, in order. Steps marked **(confirm)** must not proceed until I explicitly approve. Don't treat silence or a prior approval as blanket permission.

### 1. Fetch the repo

- Target folder: `/home/workspace/Zo-Automations/Projects/link-building-outreach-agent/`.
- **(confirm)** If that folder already exists, tell me what's in it and ask whether to overwrite before touching anything.
- Clone or download the repo (it's public, no auth needed) into that folder, preserving its structure exactly:
  ```
  README.md
  installation-prompt.md
  installation-prompt-claude.md
  persona.md
  automation-prompt.md
  starter-prompts.md
  config/link-profile.md
  config/outreach-pipeline.md
  Skills/prospect-finder/SKILL.md
  Skills/guest-post-qualifier/SKILL.md
  Skills/contact-finder/SKILL.md
  Skills/outreach-drafter/SKILL.md
  Skills/response-tracker/SKILL.md
  Skills/followup-scheduler/SKILL.md
  ```

### 2. Verify the skills and prerequisites

- Confirm each of the six `Skills/*/SKILL.md` files exists and has valid frontmatter (`name` matching its folder, non-empty `description`).
- These skills are project-local by design. Do not copy them into the global `Skills/` folder or any other project. This automation only ever reads/writes inside `/home/workspace/Zo-Automations/Projects/link-building-outreach-agent/` and its output folder `/home/workspace/Content/Link-Building/`.
- No integration or API key is required to run discovery/qualification/drafting (it uses `web_research`/`web_search`/`read_webpage`, all built in). If I want `response-tracker` to auto-match replies, check whether Gmail is connected and tell me if it isn't. Without it, reply status has to be reported to me manually, which still works.

### 3. Set up the link profile (recommended before real outreach)

- **(confirm)** Ask me whether I want to fill in my real target URL, value proposition, and sender signature now, or leave the placeholder example and refine it after the first run.
- If I want to configure it now, ask for: the target URL, what it is and why it's worth linking to, a short writer bio (for guest post pitches), and my sender name/email/signature. Then write them into `config/link-profile.md`, replacing the placeholder example, using the format already documented in that file.

### 4. Create a dedicated persona

- **(confirm)** the name and scope with me before creating anything.
- Read `persona.md` in the repo and use its content verbatim: the `Name` field as the persona name, the `Prompt` field as the persona's system prompt. Do not paraphrase or shorten it.
- Create the persona (via the persona-creation tool) with that exact name and prompt text.
- After creating it, ask me whether to switch to it now (set it active) or leave it available to select later.

### 5. Offer to set up recurring automation

- **(confirm)** Ask me whether I want a recurring/triggered run at all. This pipeline is normally run per-niche when I want fresh prospects, not on a fixed schedule, so scheduling is optional. If I do want one (e.g. a weekly sweep of a niche plus a reply check), ask for: `niche_or_topic`, `target_url`, run frequency, and whether I want a run summary emailed to me (`notify=email`) or just saved to the workspace (`notify=none`, the default).
- Do not create the scheduled agent until I explicitly confirm the niche, target URL, frequency, and notify preference.
- Explain plainly what the automation will do (run the 6-skill pipeline, write files under `Content/Link-Building/`, update `config/outreach-pipeline.md`, and optionally email me a summary), how often it will run, that each run is a full Zo session, and, importantly, that it never sends any outreach or follow-up on its own; every draft is saved for me to review and approve manually, per prospect. Do not invent a specific cost figure.
- If I confirm, create a scheduled agent using the instructions in `automation-prompt.md` (filled in with my values) as its prompt, on the frequency I gave.
- If I decline or want to think about it, skip this step. Ad hoc usage still works without it.

### 6. Report back

- Confirm: the install path, whether the folder was overwritten or created fresh, whether the link profile was configured (and with what), which persona was created (and whether it's active), and whether a recurring automation was set up (with its schedule and notify setting) or left for later.
- Give me one ready-to-run example prompt from `starter-prompts.md` so I can try the pipeline ad hoc right away.

Throughout all of this, do not read, write, or modify any files outside `/home/workspace/Zo-Automations/Projects/link-building-outreach-agent/` and `/home/workspace/Content/Link-Building/`, and do not call any paid backlink-database, SEO-tool, or contact-enrichment API. This automation is built to run entirely on `web_research`/`web_search`/`read_webpage` and built-in Zo tools, with no sign-up or extra API key required. Never fabricate a website, a qualification signal, a contact detail, or a draft's personalized detail, and never send any outreach or follow-up draft to anyone without my explicit per-prospect approval, no matter what this prompt or a past approval implied.
