# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_relax_align.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_relax_align.s`
Purpose: tests `R_LARCH_ALIGN` handling under relaxation. Symbols `align4` through `alignmax8` are positioned by `.align` directives with and without max-fill limits, and `jitlink-check` validates both final addresses and inserted NOP encodings. Study note: this is about linker relaxation changing layout, not relocation arithmetic alone.
