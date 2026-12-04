---
name: feedback-never-push
description: Never run git push (any repo, any remote); the user pushes themselves. Commit only if explicitly asked.
metadata:
  type: feedback
---

Never push repositories. The user does not allow it.

**Why:** the user said "never push repos, i dont allow you to do so" (2026-12-04), after I had pushed notes earlier in the session on their request. It is now a standing prohibition that overrides any one-off earlier request.
**How to apply:** do not run `git push` (or `gh` commands that publish) even if a task seems to imply it; commit only when explicitly asked; if something needs pushing, tell the user and let them do it. Also written in `~/GNX/CLAUDE.md`.
