# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-saturating-rounding-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-saturating-rounding-shift.s`
Purpose: scalar variable-count saturating rounding shifts `sqrshl` and `uqrshl`. Important symbols are `b/h/s/d` scalar arrangements; config is `+neon`. Integration role is the scalar node in the shift-family matrix; risk is only positive-path encoding coverage. Study note: compare directly with scalar `sqshl/uqshl` to isolate the rounding-bit effect.
