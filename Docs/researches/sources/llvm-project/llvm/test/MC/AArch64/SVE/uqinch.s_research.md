# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqinch.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqinch.s`
Positive test for `uqinch` scalar and `z0.h` vector encodings, aliases, full pattern set, and MOVPRFX compatibility. Important symbols are `pow2`, `vl*`, and literal patterns `#14..#28`; study it as another width-specialized member of the `uqinc*` family.
