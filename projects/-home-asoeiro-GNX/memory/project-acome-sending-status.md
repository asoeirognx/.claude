---
name: project-acome-sending-status
description: State of the ACOME sending_idoc_to_xcbl corrections work as of 2026-12-04 (v1.8.1 verified; what is open)
metadata:
  type: project
---

ACOME IDoc->XCBL mapping is at v1.8.1: Hypercare points 21, 22, 24, 25, 26 (+27 VAT lines) implemented and verified on synthetic and original test sets (2026-12-04). User moved on to another topic for this client.

**Why:** records what was decided so a later session does not redo or re-litigate it.
**How to apply:** read `environments/acome/doc/mapping_ongoing/sending_idoc_to_xcbl/notes/STATUS.md` first (done/open/decisions) and `notes/SYNTHETIC_TESTS.md`. Open items: 503 in the step-2 lookup, Hypercare 23, KO rows 14/15; point 20 belongs to the user. Related: [[acome-mapping-workflow]], [[feedback-rte-edit-markers]].
