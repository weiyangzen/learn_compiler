# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-unpredictable.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-unpredictable.s`
Purpose: ensures `ldr =imm` does not optimize to unpredictable `mov` forms when destination is `pc` or `sp`. Important symbols are `ldr pc, =0x4` and `ldr sp, =0x8` across ARM, Thumb2, and Thumb1/Darwin variants. Integration role is safe pseudo lowering that respects architectural unpredictability; risk is over-aggressive move optimization.
