# Research: sources/llvm-project/llvm/test/MC/X86/apx/bzhi-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/bzhi-intel.s`
- Purpose: Intel-syntax APX `bzhi` coverage.
- Important details: validates `bzhi dst, src, index` ordering across register and typed memory forms, plus `{nf}`/`{evex}` decorator handling.
- Integration/risk/study notes: parser-parity companion to the AT&T file; useful when studying how Intel syntax expresses APX ternary BMI2 instructions.
