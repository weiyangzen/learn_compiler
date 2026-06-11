# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-tailr.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-tailr.s`
- Purpose: relocation test for microMIPS `j` targeting a local label in the same file.
- Important symbols/config: `foo` contains a plain `addiu` plus `j foo`; checks `fixup_MICROMIPS_26_S1` and final `R_MICROMIPS_26_S1`.
- Integration/risk/study notes: similar to `micromips-jump26.s` but uses `j` rather than `jal` and keeps a concrete preceding instruction in the block.
