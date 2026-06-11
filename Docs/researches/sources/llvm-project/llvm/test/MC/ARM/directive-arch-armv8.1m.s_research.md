# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8.1m.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8.1m.s`
Purpose: alias test for `.arch armv8.1m.main`, canonicalizing to `armv8.1-m.main`. Important outputs mirror the non-alias file; integration is parser normalization for dotted-vs-short names; risk is duplicate behavior.
