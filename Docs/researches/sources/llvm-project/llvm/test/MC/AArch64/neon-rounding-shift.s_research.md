# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-rounding-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-rounding-shift.s`
Purpose: tests vector variable-count rounding shifts `srshl` and `urshl`. Important symbols are signed vs unsigned forms and inclusion of `.2d`, unlike some narrower integer families; config only needs `+neon`. Integration role is part of the variable-shift matrix later mirrored in scalar files and saturating variants; risk is that immediate forms are elsewhere, so full shift coverage spans multiple files. Study note: this is the non-saturating, variable-count counterpart to `neon-saturating-rounding-shift.s`.
