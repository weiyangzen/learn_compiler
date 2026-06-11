# Research: sources/llvm-project/llvm/test/MC/X86/sha512-32-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sha512-32-intel.s`
Purpose: Intel-syntax mirror for the 32-bit SHA512 instructions. Important config: operand order `dest, src1, src2`. Integration role: dialect parity; risk is Intel ordering bugs for ternary vector ops.
