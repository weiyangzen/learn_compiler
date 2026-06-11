# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-code-data-mix.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-code-data-mix.s`
Purpose: ensures x86 objdump stops disassembling when it reaches an object symbol `bar` and dumps the trailing string bytes as data. Important symbols are function `foo` and object `bar`. Integration role is code-vs-data classification based on symbol type; risk is heuristic regressions.
