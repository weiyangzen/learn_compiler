# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-shift.s`
Purpose: minimal scalar variable shifts `sshl` and `ushl`. Important symbols are `d` registers only; config is `+neon`. Integration role is smoke coverage for scalar non-rounding variable shifts, complementing rounding and saturating scalar files; risk is very narrow scope. Study note: helpful mainly as an anchor when tracing the scalar shift family across files.
