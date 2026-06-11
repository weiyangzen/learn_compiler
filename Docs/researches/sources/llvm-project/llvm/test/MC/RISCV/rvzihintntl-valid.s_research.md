# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzihintntl-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntl-valid.s`
Purpose: validates how `ntl.*` assemble/disassemble. Important symbols/config: `ntl.p1/pall/s1/all` encode as specific `add zero, zero, <reg>` HINT forms, and are accepted with or without `+zihintntl`. Dependencies/integration: checks alias-free printer output and psABI-driven always-available acceptance; risk/study note: this relies on non-obvious alias semantics, so it is a policy regression test more than an ISA one.
