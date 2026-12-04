---
name: acome-mapping-workflow
description: "Workflow for ACOME Generix mapping corrections (sending_idoc_to_xcbl / receiving_xcbl_to_idoc): what to edit and the test loop"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 86fd1a9d-dba2-4b96-ae4f-2e039e18fa0d
  modified: 2026-12-04T11:28:45.256Z
---

In `GNX/environments/acome/doc/mapping_ongoing/`, `sending_idoc_to_xcbl` (IDoc INVOIC02 -> XCBL) and `receiving_xcbl_to_idoc` (reverse) are corrected by editing files only.

- Edit `current_rte/<name>.rte`; edit `current_schema/` only if strictly needed.
- Do not try to run the mapping. The user processes it themselves and drops results in `output_result/`; then analyze whether the output matches the intended correction.

**Why:** Claude has no Generix runtime here; the user runs the mapping.
**How to apply:** After each edit batch, stop and wait for `output_result/` instead of claiming the fix works. `exports/` is reference only (unpacked .bar).
