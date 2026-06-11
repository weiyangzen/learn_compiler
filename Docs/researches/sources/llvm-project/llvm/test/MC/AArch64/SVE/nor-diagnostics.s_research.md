# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/nor-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nor-diagnostics.s`
Purpose: diagnostic twin of `nand-diagnostics.s` for predicate `nor`. It enforces `.b` predicate typing and zeroing-only mode. Risk: keeps predicate-logic syntax distinct from vector NOR/ORN forms.
