# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmulh-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrdmulh-diagnostics.s`
Negative coverage for `sqrdmulh`, validating indexed register class restrictions, lane bounds, illegal width combinations, invalid indexed `.b` forms, and `movprfx` incompatibility. The study value is in comparing it with `sqdmulh-diagnostics.s`: same lane grammar, different opcode family.
