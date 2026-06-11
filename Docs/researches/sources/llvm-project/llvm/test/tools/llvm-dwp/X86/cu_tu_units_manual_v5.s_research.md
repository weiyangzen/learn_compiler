# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_tu_units_manual_v5.s`
Purpose: v5 analogue of the manual CU/TU index test. Important bits: two `DW_UT_split_type` units followed by one `DW_UT_split_compile`, with expected `.debug_cu_index` version `5` and `.debug_tu_index` entries. Dependencies/integration: validates v5 DWP index layout and manual regeneration path. Risks/study notes: useful contrast with the v4 file because v5 packs TUs into `.debug_info.dwo`.
