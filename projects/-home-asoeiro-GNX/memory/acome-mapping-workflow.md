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

**Deployment check:** the platform runs the script deployed in the RTE studio, not the git file. Before analyzing results, confirm the version (task log line `ACOME_SENDING_IDOC_TO_XCBL.rte v <ver> - <date> begins...`) — scenario-1 results on 2026-12-04 came from the old v1.7.0 because v1.8.0 was not yet deployed. Test layout: `input_tests/test_scenarioN/<nature>` with outputs in `output_result/test_scenarioN/<nature>` (zips of .xcbl are possible; extract in scratch). Expected results of the synthetic set: `sending_idoc_to_xcbl/notes/SYNTHETIC_TESTS.md`.
