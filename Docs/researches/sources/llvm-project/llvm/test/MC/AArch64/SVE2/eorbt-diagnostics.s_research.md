# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/eorbt-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eorbt-diagnostics.s`
Negative parser test for `eorbt`, limited here to width consistency and predicated-MOVPRFX hazard reporting. Even though the visible slice is small, it still shows the integration pattern used throughout SVE2 diagnostics: feature-enabled assembly plus exact error-string checks for parser and MOVPRFX safety logic.
