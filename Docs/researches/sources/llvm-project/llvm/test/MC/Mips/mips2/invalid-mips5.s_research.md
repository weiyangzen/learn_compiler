# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips5.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips5.s`
Negative `llvm-mc`/`FileCheck` test for `-triple=mips-unknown-linux -mcpu=mips2`; it verifies that MIPS5, MIPS64, paired-single, indexed FP memory, conditional move, and nonzero `fcc` forms are rejected when only MIPS2 is enabled. Important visible knobs are `.set noat`, stderr checking via `not llvm-mc`, and two diagnostic classes: generic missing CPU feature vs. “non-zero fcc register doesn't exist”; the long opcode list is integration coverage for parser+feature gating, but it is brittle to diagnostic wording and line movement.
