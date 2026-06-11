# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclb-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/adclb-diagnostics.s`
Negative SVE2 test for `adclb`, enforcing legal element widths (`.s` and `.d` only in the visible file) and predicated-MOVPRFX hazards. It depends on SVE2 feature gating and the shared movprfx post-check.
