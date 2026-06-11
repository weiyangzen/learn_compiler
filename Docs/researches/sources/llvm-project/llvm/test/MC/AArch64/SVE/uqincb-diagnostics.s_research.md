# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincb-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincb-diagnostics.s`
Negative parser test for `uqincb`, the increment counterpart of `uqdecb`. It exercises the same register-form, immediate-range, and pattern validation paths without MOVPRFX cases, so its integration role is mostly parser/diagnostic coverage rather than hazard analysis.
