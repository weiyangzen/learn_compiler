# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/dead-stripped.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/dead-stripped.cpp`
Parallel-linker test source for dead-stripped debug entities: namespace `N` contains dead globals/functions, while top-level `foo()` keeps the CU alive. FileCheck expectations focus on pruning `low_pc`, `high_pc`, and locations for dead imported entities without deleting required namespace/import structure.
