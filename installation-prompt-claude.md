# Link Building Outreach Agent: Installation Prompt (claude.ai)

Paste everything below the line into a **new claude.ai chat** and send it. It's self-contained, the AI reading it has no memory of how this project was built, so it spells out every step. Swap the repo URL first if you're installing from a fork.

This path is for claude.ai (Cowork), not Claude Code. It requires a plan with Skills and code execution enabled (Pro, Max, Team, or Enterprise). Before sending this prompt, go to **Settings → Capabilities** and turn on **Code execution**, **File creation**, and **Web search**, they're required for the steps below to work.

---

Help me install the "Link Building Outreach Agent" automation from this public GitHub repo:

`https://github.com/robort-gabriel/link-building-outreach-agent`

Do the following, in order. Steps marked **(confirm)** must not proceed until I explicitly approve. Don't treat silence or a prior approval as blanket permission.

### 1. Fetch the six skills

- Using web search / fetch, retrieve the raw contents of these six files from the repo:
  ```
  Skills/prospect-finder/SKILL.md
  Skills/guest-post-qualifier/SKILL.md
  Skills/contact-finder/SKILL.md
  Skills/outreach-drafter/SKILL.md
  Skills/response-tracker/SKILL.md
  Skills/followup-scheduler/SKILL.md
  ```
- Confirm each file has valid frontmatter (`name` matching its skill folder, non-empty `description`). If any file can't be fetched or looks malformed, stop and tell me which one and why, rather than guessing its contents.

### 2. Package each skill as its own zip

- Using code execution, create six separate folders (one per skill name above), each containing only that skill's `SKILL.md`, then zip each folder individually.
- Skills must be uploaded to claude.ai as one zip per skill, never the whole set as a single zip. Give me all six `.zip` files to download.
- Tell me plainly: I still need to go to **Settings → Capabilities → Skills** myself and upload each zip, then toggle it on, that part can't be done from inside a chat.

### 3. Fetch the config and instruction files

- Fetch the raw contents of:
  ```
  config/link-profile.md
  config/outreach-pipeline.md
  persona.md
  automation-prompt.md
  starter-prompts.md
  ```
- Turn `config/link-profile.md`, `config/outreach-pipeline.md`, and `persona.md` into downloadable files exactly as fetched (I'll upload these as Project knowledge files myself).
- **(confirm)** Ask me whether I want to fill in my real target URL, value proposition, and sender signature in `link-profile.md` now, or leave the placeholder example and refine it after the first run. If I give you real profile info, replace the placeholder and regenerate the downloadable file.

### 4. Draft the Project custom instructions

- Using `automation-prompt.md`'s content (objective + steps) and `persona.md`'s prompt text, draft a single combined custom-instructions text suitable for pasting into a claude.ai Project's custom instructions field. It should describe: the six-stage pipeline (`prospect-finder` → `guest-post-qualifier` → `contact-finder` → `outreach-drafter` → `response-tracker` → `followup-scheduler`), that every stage only uses public web search (never a paid backlink-database, SEO-tool, or contact-enrichment API), that no website, qualification signal, contact detail, or draft detail may be fabricated, that outreach and follow-up drafts are never sent automatically (always wait for my explicit per-prospect approval), and that the pipeline tracker only ever gets `qualified`/`contact-found`/`drafted`/`followup-drafted`/real-reply-based status rows written automatically.
- Show me the drafted text before I use it. Don't shorten or drop the no-fabrication or no-auto-send rules. They are load-bearing.

### 5. Guide me through creating the Project

- Tell me the exact manual steps: create a new Project named "Link Building Outreach Agent", paste in the custom instructions from step 4, and upload `config/link-profile.md`, `config/outreach-pipeline.md`, and `persona.md` (from step 3) as Project knowledge files.
- Explain that chats inside this Project will then have the pipeline logic, my link profile, and the skills in scope automatically, and that file creation inside a Project chat is chat-scoped, not a persistent folder tree, so I'll need to download outputs I want to keep and periodically re-upload an updated `outreach-pipeline.md` if I want it to stay current context.

### 6. Offer a scheduled run

- **(confirm)** Ask me whether I want recurring/triggered runs via Claude Cowork's Scheduled Tasks at all. This pipeline is normally run per-niche when I want fresh prospects, not on a fixed schedule, so this is optional. If I do want one (e.g. a weekly sweep of a niche plus a reply check), ask what niche, target URL, frequency, and whether I want a run summary or just saved drafts.
- Explain plainly that Scheduled Tasks run in the cloud on the schedule I set, using the same instructions from `automation-prompt.md`, and that no matter the schedule, no outreach or follow-up draft is ever sent automatically. Every draft still needs my manual review and approval.
- Since Scheduled Tasks are set up through claude.ai's own scheduling UI rather than from inside a chat, give me the exact task description text to paste in when I create it there.

### 7. Report back

- Confirm: which files were fetched successfully, the six zip files are ready for me to download and upload manually, whether the link profile was filled in (and with what), the drafted Project custom instructions, and whether I want to set up a Scheduled Task (and its niche/frequency/notify preference) or leave it for later.
- Give me one ready-to-run example prompt from `starter-prompts.md` so I can try the pipeline ad hoc once the Project is set up.

Throughout all of this, never fabricate a website, a guest-post/resource-link signal, a contact detail, or a draft's personalized detail, never call a paid backlink-database, SEO-tool, or contact-enrichment API (only public web search), and never send any drafted outreach or follow-up email to anyone. This project only ever produces drafts for me to review and send myself.
