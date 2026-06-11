# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/type_dedup_v5/a.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/type_dedup_v5/a.s`
Purpose: minimal v5 DWO input for type-unit de-duplication tests. Important bits: one `DW_UT_split_type` unit with fixed type signature `5657452045627120676`, one split compile unit with DWO id `0`, and tiny abbrev table. Dependencies/integration: paired with `b.s` to verify identical type signatures are merged. Risks/study notes: intentionally omits full type DIE detail; only unit headers matter.
