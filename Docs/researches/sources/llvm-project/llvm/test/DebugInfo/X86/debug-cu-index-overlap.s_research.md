# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-cu-index-overlap.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-cu-index-overlap.s`
Purpose: negative verifier test for overlapping contributions in `.debug_cu_index`/`.debug_tu_index`. It hand-builds v5 package index tables with 2 section columns (`DW_SECT_INFO`, `DW_SECT_ABBREV`) and overlapping offset/size rows; expected behavior is that CU overlap in abbrev is diagnosed and TU overlap in info is diagnosed, while shared non-info TU sections are intentionally tolerated. Dependencies are package index parsing in `llvm-dwarfdump --verify`. Study note: comments explain the DWARF limitation around 32-bit index offsets and shared TU non-info sections; risk is high brittleness because hashes/sections are deliberately malformed.
