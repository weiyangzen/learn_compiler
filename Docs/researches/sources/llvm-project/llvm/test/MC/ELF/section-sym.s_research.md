# Research: sources/llvm-project/llvm/test/MC/ELF/section-sym.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-sym.s`
Purpose: tests how section symbols are created when multiple `foo` sections exist, especially COMDAT/group variants. Dependencies are `llvm-mc`, `llvm-readobj`, and relocation/symbol table inspection; the key integration point is that `.long foo` must relocate to the first section symbol, with risk around section-symbol indexing and group handling.
