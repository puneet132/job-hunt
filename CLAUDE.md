# Job Hunt (AI skill)

Read `README.md` for what this project is and how it works, and `docs/PROJECT.md` for links, deploy and secrets.

## Commands
- Run: Upload `job-hunt.skill` in Claude → Settings → Capabilities → Skills
- Check before committing: Prompts in `evals/evals.json`

## Rules
- Entry point is `skills/job-hunt/SKILL.md`; detailed rules live in `references/`.
- After editing `skills/job-hunt/`, rebuild `job-hunt.skill` so the packaged file matches.
- Keep the ChatGPT (`chatgpt/`) and Gemini (`gemini/`) instructions in step with the skill.
- Never commit a filled-in `profile.md` (it's in `.gitignore`); the repo is public.
- The skill must never invent facts, links or dates, and never send anything without the user's OK.

## Scope
This repository is only for Job Hunt (AI skill). Work on other projects belongs in their own repos and chats.

## One project per chat (check this first)
- At the start of every chat, check that the request is about **this** project. If it is about a different project, or more than one repository is attached to the chat, stop before doing any work and tell Puneet: "This belongs in a new chat started on <repo>." The list of projects and repos is in `puneet132/projects-hub`.
- If the conversation drifts to another project partway through, stop and say the same thing. Do not carry on with the other project here.
- Name chats `<Project> – <task>`.
