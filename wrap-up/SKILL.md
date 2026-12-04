---
name: wrap-up
description: End-of-session wrap-up for any git repo - commit and push all finished work, then update HANDOVER.md with what this session did and what's next, and push that too. Use when the user says "commit and push everything", "update the handover", "wrap up", or is about to switch devices.
---

# Wrap up

Works in the current repo. The handover file is `HANDOVER.md` at the repo root; the `catch-up` skill reads it on the
next device or session.

1. `git status --short` and `git log --oneline @{u}..HEAD` (no upstream: say so and ask before setting one).
2. Commit what's uncommitted, one commit per finished piece with a clear message (follow the repo's commit style and
   any attribution trailer from the conversation). Don't commit half-done or failing work: leave it and say so.
   Then `git push`. If both are already clean, say so.
3. Update `HANDOVER.md`. If the repo has none, ask once whether to create one (title, a line saying what it is for,
   then a "Where things stand" section); if the user declines, skip to step 5.
   Add a dated entry at the top of "Where things stand" (or extend today's), noting the device or machine if the
   user works on more than one, and covering:
   - what was built or decided, pointing at existing docs (a module's CLAUDE.md, a backlog) instead of repeating them;
   - what was verified and what wasn't (tests, deploys/installs, manual checks);
   - what must happen next, and where (e.g. steps only the main machine can do);
   - open questions or offers the user hasn't answered.
   Keep it short; lasting lessons belong in CLAUDE.md, not here.
4. Commit the handover ("Handover: ...") and push.
5. Reply with the commits pushed and the handover's next steps in a few lines.
