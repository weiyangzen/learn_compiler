# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/LoongArch/branches.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/LoongArch/branches.s`
Purpose: validates printed branch/jump targets for many LoongArch branch forms on both 32-bit and 64-bit triples. Key symbols are `foo`, `.Llocal`, `bar`, and instructions `beq*`, `bc*`, `b`, `bl`, `jirl`, `ret`; FileCheck anchors both relative and symbolized targets. Integration role is target-address formatting in the disassembler; risk is offset-display convention changes.
