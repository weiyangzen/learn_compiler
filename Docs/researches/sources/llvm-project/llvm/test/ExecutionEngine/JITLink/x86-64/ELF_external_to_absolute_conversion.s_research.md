# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_external_to_absolute_conversion.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_external_to_absolute_conversion.s`
Purpose: regression test for converting synthetic externals like `_GLOBAL_OFFSET_TABLE_` into absolute zero-valued locals when no real GOT is needed. `main` references `_GLOBAL_OFFSET_TABLE_` and `_foo@GOTOFF`, with phony externals enabled; success proves symbol-scope demotion avoids “unexpected definition” errors. Integration role: internal symbol-state normalization during GOT elimination. Study note: this is a pure linker-graph correctness test.
