# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smax.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smax.s`
- Purpose: positive MC coverage for SME2 `smax`.
- Important symbols/config: same four-way test structure as other MC tests; `CHECK-UNKNOWN` confirms bytes decode as `<unknown>` without SME2 support.
- Dependencies/coverage: requires `+sme2`; covers pair and quad vector lists over `.h/.s/.d/.b`, with both scalar third operands and vector-list third operands.
- Integration role, risks, study notes: this is effectively the opcode matrix for `smax`; use it to compare how the same logical form is encoded across element sizes and across scalar-vs-vector source variants.
