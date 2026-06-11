# Research: sources/llvm-project/llvm/test/MC/Mips/micromips/invalid.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips/invalid.s`
- Purpose: exhaustive invalid-input suite for baseline microMIPS plus EVA.
- Important symbols/config: `-mattr=micromips,eva`; spans compressed ALU, trap, rotate, sync, EVA loads/stores, register bounds, offset bounds, paired-word ops, immediate unsigned/signed ranges, and malformed memory operands.
- Integration/risk/study notes: very wide diagnostic surface; the repeated `FIXME` comments show some known limits in operand pinpointing and constraint enforcement.
