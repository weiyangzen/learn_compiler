# Research: sources/llvm-project/llvm/test/MC/Mips/higher-highest-addressing.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/higher-highest-addressing.s`
Relocation and constant-folding test for 64-bit `%higher`/`%highest` addressing. `test1` verifies emission of `R_MIPS_HIGHEST` and `R_MIPS_HIGHER`; `test2` checks the carry-adjust formulas for boundary constants and label differences by matching resolved immediates. Integration role is correctness of 64-bit multi-part address decomposition.
