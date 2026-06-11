# Research: sources/llvm-project/llvm/test/MC/ELF/target-in-same-section.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/target-in-same-section.s`
Purpose: verifies same-section branch/call fixups are resolved statically only for local targets, while global/weak/ifunc targets still produce relocations. Important symbols are `global`, `weak`, `local`, `var`, `ifunc`; risk is over-folding relocations and changing linker semantics.
