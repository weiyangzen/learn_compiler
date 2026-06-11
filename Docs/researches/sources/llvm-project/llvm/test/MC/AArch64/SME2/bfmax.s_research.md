# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmax.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmax.s`
Positive `bfmax` coverage under `+sme2,+sve-b16b16`, with pair and quad tuple destinations and both scalar-third-operand and tuple-third-operand forms. The file’s integration role is opcode and canonical-disassembly validation for all visible operand shapes; risk is repetitive data that can hide copy/paste errors.
