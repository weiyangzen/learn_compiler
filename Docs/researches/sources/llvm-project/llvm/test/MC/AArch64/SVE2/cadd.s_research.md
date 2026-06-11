# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/cadd.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cadd.s`
Positive MC test for `cadd` across all element widths and both legal rotations. Study notes are the rotation-immediate field and the tied source/destination requirement; integration-wise it is a standard SVE2 encode/decode/feature-gating matrix.
