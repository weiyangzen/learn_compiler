# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/loclists.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/loclists.s`
Purpose: verifies `llvm-dwp` preserves `.debug_loclists.dwo` and indexes it in both CU and TU indexes. Important bits: one type unit, one compile unit, and a v5 loclists contribution with `DW_LLE_base_addressx` and `DW_LLE_offset_pair` entries. Dependencies/integration: end-to-end pack plus `llvm-dwarfdump -debug-loclists -debug-cu-index -debug-tu-index`. Risks/study notes: offset-table base math is central here.
