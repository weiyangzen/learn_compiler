# Research: sources/llvm-project/llvm/test/DebugInfo/AArch64/frame-loclistx.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/frame-loclistx.s`
Large handcrafted DWARF v5 assembly test for `DW_FORM_loclistx` and symbolizer frame variable reporting. It builds full `.debug_*` sections, a loclist table, and line info for a single local `x`; integration is `llvm-symbolizer`, and the key visible dependency is consistency between `.debug_loclists`, `.debug_info`, and line-table offsets.
