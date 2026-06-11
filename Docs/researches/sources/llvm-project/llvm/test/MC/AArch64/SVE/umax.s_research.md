# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/umax.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/umax.s`
Positive matrix for `umax` immediate `.b` form and predicated vector-vector forms across all widths, with legal `movprfx` pairings and a legal unpredicated `movprfx` before the immediate form. One visible maintenance risk is repeated identical immediate test pairs, which increase byte coverage but also add noise if encodings ever change.
