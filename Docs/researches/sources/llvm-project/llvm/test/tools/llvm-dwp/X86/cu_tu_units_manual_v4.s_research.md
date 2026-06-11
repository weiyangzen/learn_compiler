# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v4.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v4.s`
Purpose: manual DWARF4 test for generating and parsing CU/TU indexes. Important bits: separate `.debug_types.dwo` TUs, one `.debug_info.dwo` CU with `DW_AT_GNU_dwo_id`, and checks for both normal and `-manually-generate-unit-index` modes. Dependencies/integration: exercises `llvm-dwp` index creation plus `llvm-dwarfdump` index display. Risks/study notes: slot numbers and offset ranges are explicitly asserted.
