# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/cdot.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cdot.s`
Positive test for `cdot` in full-vector and indexed-lane forms, including rotations and multiple legal lane encodings. It depends on SVE2 encoder/decoder support for both full and indexed vector operands; study the indexed restricted-register encoding (`z0..z7` or `z0..z15` depending on width) and rotation field mapping.
