<h1 align="center">Link Building Outreach Agent</h1>

<p align="center">
  An AI agent automation workflow that discovers, qualifies, and contacts real link-building prospects for you.<br/>
  Turns a niche or topic into personalized outreach drafts and a tracked pipeline, built on Zo Computer and compatible with Claude AI.
</p>

<table align="center">
  <tr>
    <td align="center"><img src="assets/zo-logo.png" alt="Zo Computer" width="64" /></td>
    <td align="center"><img src="assets/claude-logo.png" alt="Claude AI" width="64" /></td>
  </tr>
</table>

<p align="center">
  <img src="assets/pipeline-diagram.svg" alt="Discover to Qualify to Outreach to Track pipeline" width="560" />
</p>

<p align="center">
  <img alt="workflow: 6-stage pipeline" src="https://img.shields.io/badge/workflow-6--stage%20pipeline-38bdf8" /> <img alt="trigger: per-niche" src="https://img.shields.io/badge/trigger-per--niche-a78bfa" />
</p>
<p align="center">
  <img alt="output: outreach drafts + pipeline" src="https://img.shields.io/badge/output-outreach%20drafts%20%2B%20pipeline-fb7185" /> <img alt="storage: Content/" src="https://img.shields.io/badge/storage-Content%2F-2563eb" />
</p>
<p align="center">
  <img alt="external APIs: none" src="https://img.shields.io/badge/external%20APIs-none-brightgreen" /> <img alt="sending: manual approval" src="https://img.shields.io/badge/sending-manual%20approval-be185d" />
</p>
<p align="center">
  <img alt="model: Claude AI" src="https://img.shields.io/badge/model-Claude%20AI-CC785C?logo=claude&logoColor=white" />
</p>

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Folder Structure](#folder-structure)

## Overview

Stop building a link-building prospect list by hand. This AI agent automation workflow runs a six-stage pipeline: it discovers websites relevant to your niche, checks each one for a real guest-post or resource-link opportunity, finds a genuine contact path, drafts a personalized outreach email referencing real detail from that site, then checks for replies and drafts a follow-up for anyone who's gone quiet. Runs entirely on free, built-in Zo Computer research tools (`web_search`, `web_research`, `read_webpage`), no paid backlink-database, SEO-tool, or contact-enrichment API required. Every skill is also compatible with Claude AI or any agentic framework, not just Zo's own routing. Nothing is ever sent automatically, every draft is saved to a file, and every prospect is logged in a local pipeline tracker for you to review and approve.

## Features

| Skill | What it does |
| --- | --- |
| `prospect-finder` | Discovers websites relevant to a niche/topic via web search and research, no paid backlink-database API. |
| `guest-post-qualifier` | Checks each prospect for a real guest-post or resource-link signal (write-for-us pages, contributor bylines, live resource pages) and marks it qualified or not. |
| `contact-finder` | Finds a real contact path (email, contact form, or social handle) for qualified prospects. Never invents a guessed address. |
| `outreach-drafter` | Drafts a personalized outreach email per prospect, matched to the qualification type and referencing real site detail. Never sends anything on its own. |
| `response-tracker` | Checks for replies (via Gmail if connected, or your manual report) and updates each prospect's status. |
| `followup-scheduler` | Finds prospects overdue for a reply and drafts one follow-up each. Never nudges anyone who already replied. |

## Requirements

- Built-in web search / research tools (`web_search`, `web_research`, `read_webpage`), no setup needed.
- Optional: Gmail connected, only used by `response-tracker` to auto-match replies. Without it, you report reply outcomes manually. No integration, API key, or paid third-party service is required or supported for research. This pipeline never calls a paid backlink-database, SEO-tool, or contact-enrichment API.
- To actually send outreach or follow-up drafts (a separate, manual step you control), Gmail or your own email client is needed. This project only ever produces the drafts, never the send step.

## Installation

### Fast path (recommended)

1. Open a **new Zo chat**.
2. Paste the entire contents of `installation-prompt.md` from this repo, with the repo URL filled in (it defaults to `https://github.com/robort-gabriel/link-building-outreach-agent`, swap it if you're installing from a fork).
3. Send it. The AI will fetch this repo into `Zo-Automations/Projects/link-building-outreach-agent/` on your Zo, verify the six skills, help you optionally fill in `config/link-profile.md`, create a dedicated "Link Building Outreach Agent" persona scoped to this project, and ask whether to run the pipeline ad hoc and/or schedule it as a recurring automation, confirming with you before creating anything that runs unsupervised.

This is the whole install: no packages, no build step, no API keys.

### Manual path

If you'd rather install by hand:

1. Clone or download this repo.
2. Copy the whole folder into your Zo workspace at `/home/workspace/Zo-Automations/Projects/link-building-outreach-agent/`, preserving the structure below. The six skills must stay project-local at `Skills/prospect-finder/`, `Skills/guest-post-qualifier/`, `Skills/contact-finder/`, `Skills/outreach-drafter/`, `Skills/response-tracker/`, `Skills/followup-scheduler/`, they are not installed globally, and moving them elsewhere breaks the project's scoping.
3. Edit `config/link-profile.md` and replace the placeholder example with your real target URL, value proposition, and sender signature.
4. (Optional) In a chat, ask Zo to create a persona for this project using the exact text in `persona.md` so you don't have to restate the pipeline every time.
5. (Optional) Connect Gmail under Integrations if you want `response-tracker` to auto-match replies; this is the only optional integration, no other API key is required or supported.
6. Try it: paste one of the examples from `starter-prompts.md` into a chat, filling in a real niche and target URL.

### Claude AI path

The six skills (`prospect-finder`, `guest-post-qualifier`, `contact-finder`, `outreach-drafter`, `response-tracker`, `followup-scheduler`) are plain `SKILL.md` files with no Zo-specific dependencies, so they also run under Claude AI. There are two ways to install, depending on whether "chat" means claude.ai (Cowork) or Claude Code.

#### claude.ai (Cowork), pure chat, no terminal

Requires a Claude plan with Skills and code execution enabled (Pro, Max, Team, or Enterprise; not available on the Free plan).

1. Open a new claude.ai chat and paste the entire contents of `installation-prompt-claude.md` from this repo, with the repo URL filled in. Claude will fetch the six skill files from GitHub, package each one into its own downloadable `.zip`, and draft your Project custom instructions and knowledge files for you.
2. Go to **Settings → Capabilities** and turn on **Code execution**, **File creation**, and **Web search**. Code execution and file creation must be on before Skills can run or write files; web search is the direct substitute for this project's `web_research`/`web_search`/`read_webpage` calls.
3. Go to **Settings → Capabilities → Skills** and upload the six `.zip` files Claude generated for you, one per skill. Skills must be uploaded as one zip per skill, not the whole `Skills/` folder as a single zip. Toggle each one on after uploading.
4. Create a **Project** named "Link Building Outreach Agent". Paste the custom instructions Claude drafted from `automation-prompt.md` into the Project's custom instructions, and upload `config/link-profile.md`, `config/outreach-pipeline.md`, and `persona.md` as Project knowledge files. Every chat inside this Project then has the pipeline logic, your profile, and the six skills in scope automatically.
5. To run it, open a chat inside the Project and paste a niche/topic and target URL (see `starter-prompts.md` for examples). With code execution and file creation on, Claude creates and edits files during the conversation, covering `prospects.md` → `qualified-prospects.md` → `contacts.md` → `outreach-drafts/`. This is chat-scoped file creation, not a persistent folder tree like the Zo version, so download the files you want to keep, and re-upload `outreach-pipeline.md` to Project knowledge periodically if you want it to stay current context for future chats.
6. For recurring runs (e.g. a periodic sweep of a niche or an inbox for replies), use Claude Cowork's **Scheduled Tasks** (Settings → Capabilities, or the schedule option in a chat) to describe the job once and set it to run on a schedule, using the same instructions from `automation-prompt.md`. Nothing is ever sent automatically either way, drafts still need your manual review and approval.

#### Claude Code (CLI, higher fidelity)

Because the skills already live at `Skills/<name>/SKILL.md` with no Zo dependencies, Claude Code can run this project close to unmodified:

1. Copy or symlink this repo's `Skills/` folder into `.claude/skills/` in your Claude Code project (Claude Code reads skills from `.claude/skills/<name>/SKILL.md`), or point Claude Code's working directory at this repo and adjust the path if you'd rather leave the structure as-is.
2. Claude Code's native `WebSearch` tool directly replaces every `web_research`/`web_search`/`read_webpage` call in the six `SKILL.md` files, no extra setup needed.
3. Because Claude Code has a real filesystem and bash, `Content/Link-Building/<niche-slug>/<date>/...` and the append-only `config/outreach-pipeline.md` work exactly as designed, with no re-upload or context loss between runs.
4. Run the six stages in order in the main thread, or as subagents if you want each stage isolated with its own context window.
5. For recurring runs, Claude Code's scheduled task support (Routines) is the closest equivalent to Zo's scheduled agents, using the same `automation-prompt.md` instructions.

No API key or extra sign-up beyond your existing Claude AI access is required for either path.

## Configuration

No secrets required. Per-run parameters, passed stage to stage:

| Parameter | Required | Default | Used by |
| --- | --- | --- | --- |
| `niche_or_topic` | Yes | - | `prospect-finder`, `guest-post-qualifier`, `contact-finder`, `outreach-drafter` |
| `target_url` | Yes | - | `prospect-finder` (relevance), `outreach-drafter` (pitch) |
| `max_prospects` | No | `15` | `prospect-finder` |
| `followup_after_days` | No | `7` | `followup-scheduler` |
| `notify` | No | `none` (`email` also supported) | automation |

Edit `config/link-profile.md` with your real target URL, value proposition, and sender signature before running this for real. `outreach-drafter` pauses instead of drafting off the placeholder example.

## Usage

**Ad hoc:** ask for each stage in sequence, or ask for the full pipeline in one request (see `starter-prompts.md`). The stages hand off through files:

```
prospect-finder        -> Content/Link-Building/<slug>/<date>/prospects.md
guest-post-qualifier   -> Content/Link-Building/<slug>/<date>/qualified-prospects.md
                           config/outreach-pipeline.md (rows added, status "qualified")
contact-finder          -> Content/Link-Building/<slug>/<date>/contacts.md
                           config/outreach-pipeline.md (status "contact-found")
outreach-drafter        -> Content/Link-Building/<slug>/<date>/outreach-drafts/<site>.md
                           config/outreach-pipeline.md (status "drafted")
response-tracker        -> config/outreach-pipeline.md (status "replied"/"accepted"/"declined")
followup-scheduler      -> Content/Link-Building/<slug>/<date>/outreach-drafts/<site>-followup.md
                           config/outreach-pipeline.md (status "followup-drafted")
```

**Recurring:** create a scheduled agent using `automation-prompt.md` as the instructions, with `niche_or_topic` and `target_url` filled in and a run frequency (e.g. weekly, to keep prospecting a niche and sweeping for replies). Scheduling a recurring agent is not done automatically by this project, confirm the frequency and set it up explicitly, since each run is a full Zo session. No matter the trigger, nothing is ever sent automatically, review and approve each draft manually before sending.

## Folder Structure

```
Zo-Automations/Projects/link-building-outreach-agent/
├── README.md
├── installation-prompt.md            # paste into a new Zo chat to auto-install everything
├── installation-prompt-claude.md     # paste into a new claude.ai chat to auto-install everything
├── persona.md                        # exact text for the dedicated "Link Building Outreach Agent" persona
├── automation-prompt.md              # instructions for the scheduled agent
├── starter-prompts.md                # example prompts
├── assets/
│   ├── zo-logo.png
│   ├── claude-logo.png
│   └── pipeline-diagram.svg
├── config/
│   ├── link-profile.md               # editable target URL, value prop, sender signature
│   └── outreach-pipeline.md          # append-only local outreach CRM
└── Skills/
    ├── prospect-finder/
    │   └── SKILL.md
    ├── guest-post-qualifier/
    │   └── SKILL.md
    ├── contact-finder/
    │   └── SKILL.md
    ├── outreach-drafter/
    │   └── SKILL.md
    ├── response-tracker/
    │   └── SKILL.md
    └── followup-scheduler/
        └── SKILL.md
```
