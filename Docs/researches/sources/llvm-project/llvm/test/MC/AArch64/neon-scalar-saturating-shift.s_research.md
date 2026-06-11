# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-saturating-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-saturating-shift.s`
Purpose: scalar variable-count saturating shifts `sqshl` and `uqshl`. Important symbols are the standard scalar lane classes and straightforward encoding checks; config is `+neon`. Integration role is baseline scalar saturating-shift coverage; risk is limited to one register tuple per width. Study note: this and the previous file show the scalar versions of the same semantic split used by vector shift tests.
