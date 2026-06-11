# Research: sources/llvm-project/llvm/test/MC/Mips/micromips32r6/relocations.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips32r6/relocations.s`
- Purpose: relocation/fixup coverage for r6 PC-relative microMIPS instructions.
- Important symbols/config: checks `balc`, `bc`, `addiupc/lapc`, `lwpc`, `beqzc/bnezc`, `jialc`, `jic`; validates fixup kinds `fixup_MICROMIPS_PC26_S1`, `PC19_S2`, `PC21_S1`, `LO16` and matching ELF relocations `R_MICROMIPS_PC26_S1`, `R_MICROMIPS_PC19_S2`, `R_MICROMIPS_PC21_S1`, `R_MICROMIPS_LO16`.
- Integration/risk/study notes: this is the r6 counterpart to baseline relocation tests, especially for new PC-relative branch/call forms.
