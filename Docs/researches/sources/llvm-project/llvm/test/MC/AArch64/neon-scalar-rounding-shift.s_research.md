# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-rounding-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-rounding-shift.s`
Purpose: scalar variable-count rounding shift coverage for `srshl` and `urshl`. Important symbols are simple `d`-register forms; config is `+neon`. Integration role is scalar counterpart to vector `neon-rounding-shift.s`; risk is extremely small sample size. Study note: useful mostly as a sanity marker that the scalar AdvSIMD encodings exist and differ from vector forms.
