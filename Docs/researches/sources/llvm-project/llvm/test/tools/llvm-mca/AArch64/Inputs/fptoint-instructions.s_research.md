# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/fptoint-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/fptoint-instructions.s`
This is a compact corpus for vector floating-point-to-integer rounding instructions `frint32x/z` and `frint64x/z` over `2d`, `2s`, and `4s` shapes. It is mainly about verifying these newer rounding opcodes and lane-width combinations are accepted and modeled. Because it only covers four mnemonics and no scalar forms, it is a narrow feature check rather than a broad conversion suite.
