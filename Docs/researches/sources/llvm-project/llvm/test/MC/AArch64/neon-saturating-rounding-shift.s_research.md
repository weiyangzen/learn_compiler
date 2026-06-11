# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-saturating-rounding-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-saturating-rounding-shift.s`
Purpose: validates variable-count saturating rounding shifts `sqrshl` and `uqrshl`. Important configuration is `+neon`; symbols mirror the non-saturating `srshl/urshl` family but add saturation semantics. Integration role is part of the full shift-operator matrix, ensuring LLVM distinguishes signedness and saturation bits correctly; risk is lack of immediate-form coverage in this file. Study note: useful to compare against both `neon-rounding-shift.s` and `neon-saturating-shift.s`.
