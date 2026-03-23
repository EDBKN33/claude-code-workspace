# Claude Code Workspace

This is the central workspace for Claude skills, subagents, and design references.

## Skills System

Claude skills live in `.claude/skills/`. Each skill has a `SKILL.md` (intent + usage) and a `scripts/` folder (Python execution scripts). Skills **auto-activate** based on what you ask — no explicit invocation needed.

**Workflow:** Write → Code Review (subagent) → QA (subagent) → Fix → Ship

**Self-annealing loop:** When a skill fails → diagnose → fix → update `SKILL.md` → system improves over time.

**Operating principles:**
- Claude makes decisions; deterministic scripts execute
- All API keys via environment variables, never hardcoded
- Cloud deliverables stay in cloud services; intermediates go in `.tmp/` (gitignored)

## Available Skills

| Skill | Description |
|-------|-------------|
| `add-webhook` | Add new Modal webhooks for event-driven execution |
| `casualize-names` | Convert formal names to casual versions for cold email personalization |
| `classify-leads` | Classify leads using LLM for complex distinctions (SaaS vs agency, etc.) |
| `create-proposal` | Generate PandaDoc proposals from client info or sales call transcripts |
| `cross-niche-outliers` | Find viral YouTube videos from adjacent niches for content patterns |
| `design-website` | Generate a premium mockup website for a prospect (buildinamsterdam style) |
| `generate-report` | Generate weekly weather reports for Canada using Open-Meteo API + PDF |
| `gmail-inbox` | Manage emails across multiple Gmail accounts with unified tooling |
| `gmail-label` | Auto-label Gmail emails into Action Required / Waiting On / Reference |
| `gmaps-leads` | Scrape Google Maps for B2B leads with website enrichment and contact extraction |
| `instantly-autoreply` | Auto-generate intelligent replies to Instantly email threads via knowledge bases |
| `instantly-campaigns` | Create cold email campaigns in Instantly with A/B testing |
| `literature-research` | Search academic literature and perform deep research reviews |
| `local-server` | Run Claude orchestrator locally with Cloudflare tunneling |
| `modal-deploy` | Deploy execution scripts to Modal cloud |
| `onboarding-kickoff` | Automated client onboarding post-kickoff: leads + campaigns + auto-reply |
| `pan-3d-transition` | Create 3D pan/swivel transition effects for videos using Remotion |
| `recreate-thumbnails` | Face-swap YouTube thumbnails to feature a specified person using AI |
| `scrape-leads` | Scrape/verify business leads via Apify, classify with LLM, enrich emails, save to Sheets |
| `skool-monitor` | Monitor and interact with Skool communities (read, post, reply, like, search) |
| `skool-rag` | Query Skool community content using RAG pipeline with vector search |
| `title-variants` | Generate title variants for YouTube videos from outlier analysis |
| `upwork-apply` | Scrape Upwork jobs and generate personalized proposals with cover letters |
| `video-edit` | Edit talking-head videos: remove silences with neural VAD, add 3D swivel transitions |
| `welcome-email` | Send welcome email sequence to new clients |
| `youtube-outliers` | Find viral YouTube videos in a niche for competitive intelligence |

## Subagents

Subagents live in `.claude/agents/` and run in parallel for quality gates:

| Agent | Purpose |
|-------|---------|
| `code-reviewer` | Unbiased code review — returns PASS/FAIL with issues by severity |
| `research` | Deep web + file research — returns answer, key findings with sources |
| `qa` | Generates and runs tests, reports results |
| `email-classifier` | Categorizes emails into Action Required / Waiting On / Reference |

## Website Design Principles

See `design-reference/` for full patterns, color tables, JS/CSS snippets, and examples.

**Key rules:**
- Single-file HTML — inline CSS, inline JS, zero build step
- Dark themes: bg `#000` or `#0e0f11`, accent options: emerald `#10b981`, yellow `#eef35f`
- Font: Inter (Google Fonts), weights 300–800, letter-spacing `-0.03em`
- Corner radii: 4–8px max — no rounded pills
- Animations: Intersection Observer reveals, easeOutQuart counters, cursor glow

## Git Workflow

After completing any meaningful unit of work, commit and push:

```bash
git add <specific-files>
git commit -m "Short, descriptive message"
git push origin master
```
