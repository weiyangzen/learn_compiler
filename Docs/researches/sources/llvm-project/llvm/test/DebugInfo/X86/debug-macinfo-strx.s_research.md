# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macinfo-strx.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macinfo-strx.s`
Purpose: same boundary test as above, but for `*_strx`-style opcode `11` inside `.debug_macinfo`. Expected result is again `DW_MACINFO_invalid`. Dependency and risk are the same: it protects the parser from conflating DWARFv5 macro encodings with legacy macinfo records.
