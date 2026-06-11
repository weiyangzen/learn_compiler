# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-sc-expansion.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-sc-expansion.s`
- Purpose: verifies how `sc` with symbol operands expands differently on microMIPS r2 versus r6.
- Important symbols/config: compares `mips32r2` and `mips32r6` disassembly; symbolic `sc` materializes `lui` on r2 but `lh $zero, 0($1)` on r6 before the final `sc` with `R_MICROMIPS_HI16/LO16`.
- Integration/risk/study notes: notable because the expansion sequence is architecture-dependent even though the source instruction is identical.
