# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/cmla.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cmla.s`
Positive coverage for `cmla` in full-vector and indexed forms across `.b/.h/.s/.d`, with multiple rotations and MOVPRFX-safe examples. Important symbols are the rotation immediates and indexed lane spellings; this file is a strong reference for complex-number SVE2 syntax and encoding diversity.
