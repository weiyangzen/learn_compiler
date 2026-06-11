# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/setffr.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/setffr.s`
Minimal positive test for `setffr`; it checks one encoding and, importantly, that the instruction requires `sve` only rather than `sve or sme`. Integration role is a feature-gate sentinel for FFR state mutation.
