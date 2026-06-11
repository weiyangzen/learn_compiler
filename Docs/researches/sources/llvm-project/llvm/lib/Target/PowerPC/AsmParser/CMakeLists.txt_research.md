# Research: sources/llvm-project/llvm/lib/Target/PowerPC/AsmParser/CMakeLists.txt

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/AsmParser/CMakeLists.txt`
- Purpose: builds the `LLVMPowerPCAsmParser` component from `PPCAsmParser.cpp`.
- Important configuration: links `MC`, `MCParser`, `PowerPCDesc`, `PowerPCInfo`, and `Support`; adds the library to the `PowerPC` component.
- Integration: this is the integrated-assembler frontend for PowerPC textual assembly.
- Study notes: dependency on both `PowerPCDesc` and `PowerPCInfo` reflects the split between instruction descriptions/MC plumbing and bare target registration.
