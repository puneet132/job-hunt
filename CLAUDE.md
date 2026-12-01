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
