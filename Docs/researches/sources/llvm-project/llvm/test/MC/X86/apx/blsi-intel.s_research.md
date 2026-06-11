# Research: sources/llvm-project/llvm/test/MC/X86/apx/blsi-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/blsi-intel.s`
- Purpose: Intel-syntax mirror of APX `blsi`.
- Important details: same register and typed memory cases, with destination-first Intel ordering.
- Integration/risk/study notes: lightweight syntax parity test; compare with AT&T to see that only surface syntax changes for a unary BMI op.
