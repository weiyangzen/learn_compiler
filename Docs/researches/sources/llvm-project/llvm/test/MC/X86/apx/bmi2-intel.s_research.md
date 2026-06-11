# Research: sources/llvm-project/llvm/test/MC/X86/apx/bmi2-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/bmi2-intel.s`
- Purpose: Intel-syntax companion for APX BMI2 instructions.
- Important details: same mnemonic groups and coverage as AT&T, with Intel ordering such as `mulx dst1, dst2, src` and explicit memory size annotations.
- Integration/risk/study notes: high-value for parser parity because BMI2 instructions already have nontrivial operand roles; this catches mismapped Intel operand positions without changing encoder expectations.
