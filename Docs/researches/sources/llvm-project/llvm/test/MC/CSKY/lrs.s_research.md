# Research: sources/llvm-project/llvm/test/MC/CSKY/lrs.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/lrs.s`
Purpose: validates `lrs32.{b,h,w}` relocations for data-offset immediates against symbols, sections, absolutes, and local labels. Important relocation kinds are `R_CKCORE_DOFFSET_IMM18*`; integration is non-PC-relative data-reference relocation encoding, with risk around width-specific scaling (`_2`, `_4`).
