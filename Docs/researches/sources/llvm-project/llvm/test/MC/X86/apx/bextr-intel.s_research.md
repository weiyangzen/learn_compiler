# Research: sources/llvm-project/llvm/test/MC/X86/apx/bextr-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/bextr-intel.s`
- Purpose: Intel-syntax companion for APX `bextr`.
- Important details: validates `bextr dst, src, control` ordering with register and typed memory forms, matching the AT&T encodings exactly.
- Integration/risk/study notes: useful for checking that parser operand reordering feeds the same encoder contracts as the AT&T tests.
