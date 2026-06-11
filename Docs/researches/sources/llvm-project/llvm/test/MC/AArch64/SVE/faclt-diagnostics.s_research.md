# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/faclt-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/faclt-diagnostics.s`
Negative coverage for `faclt`, mirroring `facle-diagnostics.s`: invalid `.b` predicate-result forms, no FP literals, and movprfx restrictions. It protects the parser side of the alias pair with `facgt`.
