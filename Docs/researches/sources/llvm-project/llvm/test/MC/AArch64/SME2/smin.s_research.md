# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smin.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smin.s`
- Purpose: positive MC coverage for SME2 `smin`.
- Important symbols/config: same encode/disassemble/feature-gate/unknown-decode pattern as sibling opcode tests.
- Dependencies/coverage: requires `+sme2`; spans pair and quad list forms for `.h/.s/.d/.b`, with scalar and vector-list third operands, matching the structural coverage of `smax.s`.
- Integration role, risks, study notes: this is the signed-min counterpart to `smax.s`; study it together with `smax.s` to isolate opcode-bit differences while keeping operand grammar constant.
