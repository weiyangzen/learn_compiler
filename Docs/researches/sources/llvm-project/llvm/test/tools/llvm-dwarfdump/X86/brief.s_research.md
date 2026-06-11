# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/brief.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/brief.s`
Positive formatting test for non-verbose output. It emits a small Mach-O CU with `main`, `int`, a basic line table, and Apple accelerator tables, then checks that non-requested sections and verbose artifacts (`DW_FORM`, `.debug_str`, type-reference expansions) are hidden while `.debug_line` is rendered as a table. Integration target is output-mode selection rather than DWARF semantics. Risk lies in presentation changes: column headers and omission rules are part of the contract here.
