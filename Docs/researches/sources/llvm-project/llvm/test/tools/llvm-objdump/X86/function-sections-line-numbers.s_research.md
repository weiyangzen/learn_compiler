# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/function-sections-line-numbers.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/function-sections-line-numbers.s`
Purpose: reduced DWARF5 test ensuring `--line-numbers` associates each function-section with its own source line when `-ffunction-sections` is used. Important pieces are `.text._Z2f1v`, `.text._Z2f2v`, DWARF5 compile-unit ranges via `.debug_rnglists`, and line-table entries. Integration role is line-table/range resolution across split text sections; risk is DWARF5 range/address table interpretation.
