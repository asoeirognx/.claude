---
name: project-acome-ereport-status
description: ACOME e-reporting (Flux 10) folder mapping_ereport: layout, findings and open questions as of 2026-12-04
metadata:
  type: project
---

Folder `environments/acome/doc/mapping_ongoing/mapping_ereport` (user: stay there until told otherwise). Layout mirrors sending flow; analysis in its `notes/STUDY.md`, spec in `notes/XLSX_MAPPING_FAITHFUL.md` / `XLSX_MAPPING_EN.md`.
- Spec xlsx: 65 visible rows (of 407) are the real Flux 1/10 scope; target looks like Flux 10.1 `eReportingTransaction10_1.xsd`; standard `PDP_INV_XCBL_TO_FLUX10.rte` exists only as CMA reference.
- Bar `ACOME_E-REPORTING_IDOC_TO_XCBL-1.0.bar` delivered (its rte = sending rte). New `ACOME_EREPORTING_IDOC_TO_XCBL.rte` v1.0.0 + XSD created in current_rte/current_schema (2026-12-04); amounts provisional; user set aside the business questions (amount rules, SIREN, BT-63, address). See notes/STATUS.md.
- 8 test IDocs are AP vendor docs (reverse-charge E7/E8/E9), in `input_tests/test_scenario0/` flat (e-reporting only: just input and output, no nature sub-folders).

**Why:** open questions (which bar, target format, amount rules) were asked 2026-12-04. **How to apply:** check STUDY.md §5 for the user's answers before coding; see [[project-acome-sending-status]].
