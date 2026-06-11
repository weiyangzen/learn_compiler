# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl1n-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl1n-diagnostics.s`
Negative diagnostics for `bsl1n`, identical in structure to `bsl-diagnostics.s` but for the “first source negated” variant. It protects operand tying, width checks, and movprfx hazard handling.
