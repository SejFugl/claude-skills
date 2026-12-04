---
name: catch-up
description: Start-of-session catch-up for any git repo - git pull the latest changes, then read HANDOVER.md if the pull changed it and summarise what's new. Use when the user says "pull and read the handover", "catch up", "what changed", or starts a session on another device.
---

# Catch up

Works in the current repo. The handover file is `HANDOVER.md` at the repo root (written by the `wrap-up` skill);
the newest entry sits at the top of its "Where things stand" section.

1. Note the current commit: `git rev-parse HEAD`.
2. `git pull`. If it fails (local changes, conflicts, no upstream), stop and report; don't stash or reset.
3. If nothing came in, say so in one line and stop.
4. Otherwise show `git log --oneline <old>..HEAD` and check `git diff --stat <old> HEAD -- HANDOVER.md CLAUDE.md`.
5. If `HANDOVER.md` changed, read the new part (`git diff <old> HEAD -- HANDOVER.md`, plus the newest entry's "Next"
   and open items if the diff alone doesn't show them). If it didn't change, say so and skim the commit list instead.
   If the repo has no `HANDOVER.md`, report from the commits alone.
6. Report briefly: how many commits came in, what the handover's newest entry says (what was built, what's
   tested/deployed, the "Next" items and open decisions for the user), what the commits show beyond the handover,
   and whether the root `CLAUDE.md` changed (new URLs, commands, rules). Lead with what's next; no full retelling.
