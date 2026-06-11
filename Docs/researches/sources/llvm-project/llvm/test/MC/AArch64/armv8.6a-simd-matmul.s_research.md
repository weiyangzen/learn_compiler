# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-simd-matmul.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-simd-matmul.s`
Positive/gating coverage for FEAT_I8MM instructions `smmla`, `ummla`, `usmmla`, `usdot`, and `sudot`, including indexed-lane forms. It verifies exact encodings under `+i8mm` or `+v8.6a`, and requires `i8mm` when explicitly removed. Study note: together with the error file, this defines the valid operand space quite clearly.
