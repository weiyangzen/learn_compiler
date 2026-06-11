# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/disassemble-code-data-mix.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/disassemble-code-data-mix.s`
Purpose: ensures ARM objdump distinguishes code from embedded data/objects and prints relocations when requested. Important symbols are data object `myInt`, function `main`, label `.L3` holding `.word myInt`, and object `myStr` placed after code. Integration role is disassembly/data-dump boundary handling plus relocation display; risk is symbol-type or section-boundary heuristics misclassifying trailing string/data.
