# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/asr-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asr-diagnostics.s`
Large negative test for `asr`, covering immediate ranges per element width, tied-destination rules for predicated forms, width matching for vector shift-source forms, predicate range, and movprfx unpredictability. It doubles as a compact specification of the legal immediate domain: `[1,8]`, `[1,16]`, `[1,32]`, `[1,64]`.
