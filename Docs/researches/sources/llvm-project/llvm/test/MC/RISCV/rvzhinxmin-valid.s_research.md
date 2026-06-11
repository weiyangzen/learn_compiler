# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzhinxmin-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzhinxmin-valid.s`
Purpose: minimal positive coverage for `+zhinxmin`. Important symbols/config: only `fcvt.s.h` and `fcvt.h.s`, including default/dynamic and explicit `rup` rounding behavior. Dependencies/integration: checks the reduced HINX-minimal conversion subset; risk/study note: tiny scope, but it isolates the extension boundary cleanly.
