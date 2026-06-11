# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bgrp.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bgrp.s`
Positive encode/decode test for `bgrp` across all element widths and both `sve-bitperm` feature spellings. Integration role is the same as `bdep/bext`: pin feature gating, encoding, and `<unknown>` fallback without the extension.
