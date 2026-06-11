# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bgrp-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bgrp-diagnostics.s`
Negative diagnostics for `bgrp`, another bitperm instruction, checking width consistency and MOVPRFX incompatibility. It is small but important because feature-gated instruction families often share parser tables and regress together.
