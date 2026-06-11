# Research: sources/llvm-project/llvm/test/Examples/OrcV2Examples/Inputs/argc_sub1.c

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/Examples/OrcV2Examples/Inputs/argc_sub1.c`
Purpose: tiny input program for ORC v2 example tests. It exposes `sub1(int)` and `main(int,char**)` returning `sub1(argc)`, so integration is likely simple JIT/execution plumbing rather than algorithmic logic.
