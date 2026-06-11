# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxv.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmaxv.s`
- Positive scalar-result reduction coverage for `fmaxv`.
- Confirms legal `h/s/d` result types, SVE/SME gating, and decoder behavior when SVE is absent.
- Integration role is the NaN-propagating counterpart to `fmaxnmv.s`.
