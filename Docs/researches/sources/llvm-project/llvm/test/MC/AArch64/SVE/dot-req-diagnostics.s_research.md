# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dot-req-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dot-req-diagnostics.s`
Negative test for `.req` aliases bound to typed SVE predicate/vector registers, which should be rejected because aliases must target untyped `pN`/`zN`. This is purely parser-quality coverage for register alias definitions, not instruction encoding.
