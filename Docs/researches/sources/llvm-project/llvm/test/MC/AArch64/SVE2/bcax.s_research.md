# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bcax.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bcax.s`
Positive test for `bcax` plus its `.b/.h/.s` aliases printing canonically as `.d`. It verifies alias normalization, encoding stability, feature gating, and MOVPRFX-safe use; study this as a good example of architectural alias compression in disassembly.
