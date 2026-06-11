# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/debug_macro_v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/debug_macro_v5.s`
Purpose: v5 macro-section support test for `llvm-dwp` and CU index section tables. Important bits: compile unit with `DW_AT_macros`, `.debug_macro.dwo` stream using `DW_MACRO_start_file`, `DW_MACRO_define_strx`, and `.debug_str_offsets.dwo`. Dependencies/integration: ensures macro payload is copied and indexed in `.debug_cu_index`. Risks/study notes: checks both content dumping and section-column wiring.
