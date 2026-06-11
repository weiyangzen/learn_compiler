# Research: sources/llvm-project/llvm/test/DebugInfo/X86/symbolize_function_start_v5.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/symbolize_function_start_v5.s`
Purpose: regression test for DWARF v5 split-DWARF symbolization at function start addresses. Key pieces are the hand-built skeleton CU, split `.debug_info.dwo`, `.debug_addr`, and line table for `f1`; it depends on `llvm-mc`, `llvm-symbolizer`, and `llvm-dwarfdump` agreeing that address `0x0` maps to `test.c` line-start metadata. Risk/study note: this is brittle by design because offsets, abbrev layouts, and DWARF forms are manually encoded.
