# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesperf-fixups-diagnostics.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-fixups-diagnostics.s`
Purpose: diagnostic test for Andes branch fixups. Important symbols/config: `nds.bbc` to an out-of-range label and an unaligned label should trigger “fixup value out of range” and “must be 2-byte aligned”. Dependencies/integration: tests late fixup resolution rather than parse-time immediate checks; risk/study note: valuable distinction from immediate-range parsing tests.
