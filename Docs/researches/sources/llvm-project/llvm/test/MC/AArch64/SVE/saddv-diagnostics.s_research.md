# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/saddv-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/saddv-diagnostics.s`
Negative reduction test for `saddv`; it rejects wrong destination/source width combinations, invalid `.d` source width, restricted-predicate violations, and post-`movprfx` use as unpredictable. This file is useful because it captures both width coupling (`d0` result only for certain source widths) and sequencing hazards.
