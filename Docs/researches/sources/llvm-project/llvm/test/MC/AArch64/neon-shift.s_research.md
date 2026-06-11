# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-shift.s`
Purpose: mixed vector shift test for variable-count `sshl/ushl` and immediate `shl`. Important symbols are coverage across byte through doubleword arrangements and the distinction between variable and immediate syntax in one file; config is `+neon`. Integration role is a core shift-family baseline referenced conceptually by the later rounding/saturating/immediate-specialized files; risk is no right-shift forms here. Study note: immediate `shl` uses different encoding structure from variable `sshl/ushl`, despite the similar names.
