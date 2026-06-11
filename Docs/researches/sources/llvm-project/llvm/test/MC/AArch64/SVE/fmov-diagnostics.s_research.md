# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmov-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmov-diagnostics.s`
- Broad negative test for SVE `fmov` aliases and immediate forms.
- Covers invalid predicate suffix for predicated immediate form, non-encodable FP immediates in both unpredicated and predicated variants, and `movprfx` incompatibility for the unpredicated immediate-broadcast form.
- Integration role is larger than most diagnostics files because `fmov` here aliases both integer-zero `mov` output and FP-immediate vector broadcasts.
