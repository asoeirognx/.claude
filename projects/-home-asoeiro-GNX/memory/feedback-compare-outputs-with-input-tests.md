---
name: feedback-compare-outputs-with-input-tests
description: "When analyzing mapping results in output_result/<nature>/, always compare each XCBL against its IDoc in input_tests/<nature>/ (match by invoice number)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 86fd1a9d-dba2-4b96-ae4f-2e039e18fa0d
  modified: 2026-12-04T13:13:10.952Z
---

`input_tests/{B2B,B2Bi,B2C}` is the user's real test set for the corrections; outputs land in `output_result/<nature>/` (flat, no per-point split — all points are tackled at once).

**Why:** I wrongly assumed the correction samples in `corrections/original/` were the tests and argued with the user about it; they told me to stop and listen.
**How to apply:** for every output, find its input by invoice number (E1EDK01/BELNR, leading zeros stripped) and compare input vs output per point (BT-3, BT-25, header texts, VAT codes, charge lines). Report what the inputs do and do not exercise; do not question which files the user ran. Related: [[acome-mapping-workflow]].

**Folder numbers do not correspond:** `output_result/test_scenarioN` need not match `input_tests/test_scenarioN`. Never infer the pairing from folder names or counts; match every output to its input by invoice number only.
