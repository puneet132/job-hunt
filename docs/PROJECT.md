# Project card: Job Hunt (AI skill)

The quick-reference facts for this project. The same card format is used in every project, and all cards are listed in the master index (puneet132/projects-hub (private, to be created)).

| | |
|---|---|
| **GitHub** | https://github.com/puneet132/job-hunt |
| **Live** | n/a (skill file, installed into Claude / ChatGPT / Gemini) |
| **Deploys** | Rebuild `job-hunt.skill` (zip of `skills/job-hunt`) and re-upload |
| **Stack** | Markdown skill + Python scripts (`skills/job-hunt/scripts/`) |
| **Run locally** | Upload `job-hunt.skill` in Claude → Settings → Capabilities → Skills |
| **Checks** | Prompts in `evals/evals.json` |
| **Secrets (names only)** | none |
| **Chat tag** | `project:job-hunt` |
| **Status** | Published |

## Where things live

- **GitHub (this repo):** all code and docs. This is the copy every chat, cloud or local, can reach.
- **Your PC:** clone this repo wherever you like; nothing in it depends on a PC path.
- **Cloud environment:** start Claude Code chats for this project with **only this repo selected**, so chats stay filed under this project. Secrets go in Vercel (or the cloud environment's settings), never in the repo.

## Starting a new chat for this project

1. In Claude Code, start a new session and select **only** `puneet132/job-hunt`.
2. Name the chat starting with the project name, e.g. "Job Hunt – <task>".
