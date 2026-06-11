# Research: sources/llvm-project/llvm/test/MC/Mips/ginv/invalid.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ginv/invalid.s`
Negative parser/validator test for the GINV ASE instructions `ginvi` and `ginvt` with `+ginv`. It checks too-few-operands, wrong operand classes, unexpected memory syntax, and 2-bit immediate range errors for `ginvt`. Integration role is precise operand grammar coverage for a small new feature surface.
