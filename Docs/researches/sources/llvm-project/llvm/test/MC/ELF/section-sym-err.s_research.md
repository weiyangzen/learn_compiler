# Research: sources/llvm-project/llvm/test/MC/ELF/section-sym-err.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-sym-err.s`
Purpose: verifies that naming a section after an already-defined symbol is rejected cleanly, including equated symbols. It exercises error reporting paths in `llvm-mc` and guards against crashes or wrong diagnostics in symbol/section namespace collisions.
