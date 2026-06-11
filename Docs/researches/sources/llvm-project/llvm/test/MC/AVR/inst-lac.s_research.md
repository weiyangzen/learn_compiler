# Research: sources/llvm-project/llvm/test/MC/AVR/inst-lac.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-lac.s`
Tests `lac Z, rN` only when `-mattr=rmw` is enabled. It validates Z-only addressing plus register field encoding; integration role is read-modify-write extension coverage, with risk centered on feature masking and Z-register operand restrictions.
