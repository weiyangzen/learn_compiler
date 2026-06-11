# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpne-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpne-diagnostics.s`
Negative coverage for `cmpne`. It checks restricted predicates, `/z` only predication, element width matching, signed immediate range `[-16,15]`, and movprfx unpredictability after both predicated and unpredicated `movprfx`.
