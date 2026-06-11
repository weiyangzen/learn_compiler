# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/ClassLayoutTest.cpp

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/ClassLayoutTest.cpp`
Synthetic C++ source used to generate a PDB for class-layout inspection in `llvm-pdbutil`. It deliberately covers nested typedefs/enums, member functions, globals, virtual inheritance, UDT kind differences (`struct`/`class`/`union`), and bitfields. Dependencies are MSVC `cl`/`link` with `/Zi` and `/GR-`; integration role is to seed rich type records for layout dumping. Risk: layout is ABI- and compiler-specific, so this source is tightly coupled to MSVC CodeView/PDB behavior.
