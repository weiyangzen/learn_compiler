# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-shift-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-shift-instructions.s`
- Purpose: tests microMIPS shift and rotate encodings plus assembler shorthand normalization.
- Important symbols/config: covers `sll/sra/srl`, variable forms `sllv/srav/srlv`, and `rotr/rotrv`; later source lines use shorthand like `sll $2, $3` and `sll $3, 7` which are expected to normalize to full operand forms.
- Integration/risk/study notes: good study file for alias resolution rules around omitted destination/source operands.
