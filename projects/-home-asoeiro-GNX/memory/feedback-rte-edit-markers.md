---
name: feedback-rte-edit-markers
description: Rule for every .rte edit - wrap changes in "! ASO - <desc> >>>>>>" / "! <<<<<< ASO" markers; header log only for major changes; never use initials CLA
metadata:
  type: feedback
---

Every time I alter an `.rte`, comment each added/modified section:
`! ASO - <brief description> >>>>>>` before it and `! <<<<<< ASO` after it. Add an `ASO` line + description to the header change log only for major changes. Never write `CLA` anywhere.

**Why:** the user (initials ASO) wants to see at a glance what was changed by hand/assistant in the mapping; "CLA" was the initials I had invented in the changelog and they rejected it.
**How to apply:** do it on every edit (also when fixing my own earlier edits); keep CRLF; bump version/PROG_VER/PROG_DATE. Also stored in `~/GNX/CLAUDE.md` and the sending_idoc_to_xcbl `CLAUDE.md`. Related: [[acome-mapping-workflow]].
