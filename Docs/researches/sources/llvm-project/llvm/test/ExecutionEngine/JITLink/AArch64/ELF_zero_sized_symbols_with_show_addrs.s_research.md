# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_zero_sized_symbols_with_show_addrs.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_zero_sized_symbols_with_show_addrs.s`
Purpose: regression test that `-show-addrs` handles zero-sized symbols gracefully. The only interesting symbol is `main` with `.size main, 0`; integration checks the reporting path rather than relocation behavior.
