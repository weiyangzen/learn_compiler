# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtnt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtnt.s`
Purpose: positive MC coverage for `fcvtnt` from `.s` to `.h` and `.d` to `.s`. Standard `RUN` lines enforce encode/decode, feature gating, and unknown-op fallback without SVE2. Integration role is opcode regression protection for narrowing convert-bottom/top family behavior; risk is sparse operand sampling. Study note: compare directly with `fcvtlt.s` to see top-vs-low/narrow-vs-wide opcode families.
