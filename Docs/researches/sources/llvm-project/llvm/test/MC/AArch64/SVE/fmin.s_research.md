# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmin.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmin.s`
- Positive test for `fmin` immediate and register encodings.
- Covers literal canonicalization, SVE/SME gating, unknown decode output, and valid `movprfx` prefixing for both immediate and vector forms.
- Integration role is the minimum-side mirror of `fmax.s`, preventing asymmetric regressions.
