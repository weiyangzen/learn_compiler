# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Core/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Core/BUILD.gn`
Builds `LLVMBOLTCore`, the main BOLT binary-analysis/rewrite core. Sources cover CFGs, functions, DWARF, relocations, emitters, and parallel helpers; deps center on LLVM `MC`, `Object`, `DWARF`, `BinaryFormat`, and `pthread`. It is the base library for most BOLT layers; risk is broad coupling and GN/CMake source-list drift.
