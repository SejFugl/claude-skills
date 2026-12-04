# claude-skills

Global Claude Code skills, shared between machines. Lives in `~/.claude/skills`; only the folders whitelisted in
`.gitignore` are tracked, so other local skills stay out.

- `catch-up`: start of a session: `git pull`, then summarise what came in and what `HANDOVER.md` says is next.
- `wrap-up`: end of a session: commit and push finished work, update `HANDOVER.md`, push again.

## On another machine

```sh
cd ~/.claude/skills        # create it if missing
git init -b main
git remote add origin https://github.com/SejFugl/claude-skills.git
git pull origin main
git branch -u origin/main
```
