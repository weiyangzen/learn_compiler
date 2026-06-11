# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/basic-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/basic-instructions.s`
This is a broad AArch64 instruction corpus used as reusable input, organized by comment blocks into arithmetic, branches, compares, logical ops, FP, conversions, loads/stores, exclusive accesses, pairs, and more. There are no embedded expectations here; the value is coverage of operand shapes, aliases, immediates, shifts/extensions, SP/WSP/XZR/WZR corner cases, and many addressing modes. Integration-wise it is a feeder file for tests that need representative baseline AArch64 syntax, but it also mixes in optional subsets such as CRC and FP/crypto-adjacent forms, so target-feature gating matters; additionally, branch targets like `test` are referenced in the visible snippet but not defined here, so standalone assembly requires extra context.
