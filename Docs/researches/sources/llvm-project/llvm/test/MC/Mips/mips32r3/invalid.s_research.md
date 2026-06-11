# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r3/invalid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/invalid.s`
Small operand-validation suite for r3 covering only the r2-inherited `cache/pref` immediate width rules and `jalr.hb` source/destination inequality. Compared with the much larger r2 invalid file, this one acts as a focused smoke test that r3 retains those assembler restrictions.
