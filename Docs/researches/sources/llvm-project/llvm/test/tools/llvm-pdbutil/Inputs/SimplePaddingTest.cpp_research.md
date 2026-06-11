# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/SimplePaddingTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/SimplePaddingTest.cpp`
Large synthetic layout corpus for padding analysis. Important symbols are many structs whose comments document intended padding scenarios: unions, aligned structs, inheritance gaps, empty bases, vftables, multiple inheritance, nested padding, aggregates, and multi-vtable inheritance. It is a comprehensive ABI fixture for `llvm-pdbutil` padding reporting; risk is high coupling to Windows/MSVC layout rules and to comments staying synchronized with emitted debug info.
