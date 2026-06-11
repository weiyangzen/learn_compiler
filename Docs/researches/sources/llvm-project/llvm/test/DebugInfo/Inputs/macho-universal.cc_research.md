# Research: sources/llvm-project/llvm/test/DebugInfo/Inputs/macho-universal.cc

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/macho-universal.cc`
Very small C++ source used to create a Mach-O universal binary (`-arch x86_64 -arch i386`). It provides one helper `inc` and `main`, just enough for symbolization/debug tests across slices.
