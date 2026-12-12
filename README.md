# claude-skills

Global Claude Code skills, shared between machines. Lives in `~/.claude/skills`; only the folders whitelisted in
`.gitignore` are tracked, so other local skills stay out.

- `catch-up`: start of a session: `git pull`, then summarise what came in and what `HANDOVER.md` says is next.
- `wrap-up`: end of a session: commit and push finished work, update `HANDOVER.md`, push again.

## In OpenCode

OpenCode reads `~/.claude/skills` as a compatibility source, so both skills already work there unchanged: the
frontmatter (`name`, `description`) is the same in both harnesses, and the skill ID comes from the folder name.

To register them as OpenCode-native skills as well, link the folders rather than copying, so one tracked copy stays
the source:

```sh
# Windows
mklink /J "%USERPROFILE%\.config\opencode\skills\catch-up" "%USERPROFILE%\.claude\skills\catch-up"
mklink /J "%USERPROFILE%\.config\opencode\skills\wrap-up"  "%USERPROFILE%\.claude\skills\wrap-up"

# macOS / Linux
mkdir -p ~/.config/opencode/skills
ln -s ~/.claude/skills/catch-up ~/.config/opencode/skills/catch-up
ln -s ~/.claude/skills/wrap-up  ~/.config/opencode/skills/wrap-up
```

Verify with `opencode api get /api/skill`: `catch-up` and `wrap-up` should report a `path` under
`~/.config/opencode/skills`, which takes precedence over the `~/.claude/skills` copy.

## On another machine

```sh
cd ~/.claude/skills        # create it if missing
git init -b main
git remote add origin https://github.com/SejFugl/claude-skills.git
git pull origin main
git branch -u origin/main
```
