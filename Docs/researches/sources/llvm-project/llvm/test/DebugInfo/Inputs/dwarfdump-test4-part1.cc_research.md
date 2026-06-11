# Research: sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test4-part1.cc

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/dwarfdump-test4-part1.cc`
First TU including the inline header and defining `c(){a();}`. The build comments show it is meant to be linked with part2 into a shared object, exercising duplicated inline debug info across TUs.
