# Research: sources/llvm-project/llvm/test/MC/ELF/weak-relocation.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/weak-relocation.s`
Purpose: ensures calls to weak symbols always produce relocations even when defined in the same section. This preserves linker override semantics and guards against incorrect local resolution.
