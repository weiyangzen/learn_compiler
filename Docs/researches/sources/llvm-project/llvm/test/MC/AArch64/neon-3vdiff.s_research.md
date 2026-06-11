# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-3vdiff.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-3vdiff.s`
Purpose: extensive encoding coverage for three-vector instructions with differing element sizes. Important families are long/widen/narrow arithmetic, signed/unsigned variants, `sqdm*`, and crypto polynomial multiply `pmull`; integration is opcode selection across type transformations, with risk in mixing signedness or `2`-suffix upper-half encodings.
