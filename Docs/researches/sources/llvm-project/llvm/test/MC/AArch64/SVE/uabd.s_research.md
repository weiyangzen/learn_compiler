# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uabd.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uabd.s`
Positive regression for predicated unsigned absolute difference `uabd` across `.b/.h/.s/.d`, plus legal `movprfx` pairings. It anchors tied-destination predicated arithmetic encoding and the standard SVE/SME feature gating pattern.
