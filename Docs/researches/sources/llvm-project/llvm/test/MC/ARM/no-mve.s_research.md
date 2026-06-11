# Research: sources/llvm-project/llvm/test/MC/ARM/no-mve.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/no-mve.s`
Negative capability test for MVE instructions under `thumbv8.1m.main-none-eabi`, with and without `+mve`. It distinguishes `mve.fp`-only ops (`vcadd.f32`, `vadd.f32`) from plain `mve` integer vector add (`vadd.i16`), showing that enabling `+mve` alone is insufficient for FP MVE. This is important integration coverage for feature gating and diagnostic precision, not encoding.
