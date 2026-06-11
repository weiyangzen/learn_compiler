# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/tu_units_v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/tu_units_v5.s`
Purpose: positive test that `llvm-dwp` generates a TU index for v5 split type units. Important bits: two `DW_UT_split_type` units and one split compile unit with zero DWO id, plus expected slot placements in `.debug_tu_index`. Dependencies/integration: focuses on TU index generation rather than CU handling. Risks/study notes: no need for full type DIEs; unit headers drive the behavior.
