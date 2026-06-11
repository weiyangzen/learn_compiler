# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips32r2.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips32r2.s`
- Purpose/coverage: validates that MIPS32r2-only instructions `di`, `ei`, `ext`, and `ins` are rejected on `mips1`.
- Integration/risk/study notes: small feature-gating sanity test; useful because these instructions are often added via late ISA predicates and can accidentally leak into older CPUs.
