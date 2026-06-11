# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1w.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1w.s`
This file does the same for `ldnt1w`, with 32-bit element scaling (`lsl #2`) and both pair/quad grouped destinations. It is a pure positive MC test with the standard encode/disassemble/unknown-feature pipeline. The main risk is repetitive expectations that are easy to desynchronize when opcode tables change.
