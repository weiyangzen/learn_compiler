# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-dspr2.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-dspr2.s`
Companion negative suite for DSP R2 instructions, extending the prior file with more packed-halfword/byte operations, additional accumulator ops, and newer compare/shuffle/multiply forms. It depends only on base `mips32r2` plus `FileCheck`ed feature-disabled errors, so its integration role is to ensure DSPR2 requires an explicit feature bit and does not leak in via the CPU default.
