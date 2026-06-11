# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/info-v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/info-v5.s`
Purpose: checks `llvm-dwp` handling of DWARF5 split compile unit headers and emitted CU index ranges. Important bits: one `DW_UT_split_compile` unit with producer/name/dwo-name/variable/base-type DIEs and expected `.debug_cu_index` version `5`. Dependencies/integration: assembled to DWO, packed, then dumped with `llvm-dwarfdump -v`. Risks/study notes: a compact positive example of v5 `.debug_info.dwo` parsing.
