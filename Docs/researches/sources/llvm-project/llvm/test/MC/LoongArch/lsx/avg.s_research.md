# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/avg.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/avg.s`
Purpose: covers signed/unsigned average instructions `vavg.*` and `vavg.*u` across widths. Role: protects LSX arithmetic-average opcode selection. Study note: exact arithmetic semantics are not executed; this is purely MC-layer coverage.
