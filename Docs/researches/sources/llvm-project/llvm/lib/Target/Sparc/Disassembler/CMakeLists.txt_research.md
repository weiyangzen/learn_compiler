# Research: sources/llvm-project/llvm/lib/Target/Sparc/Disassembler/CMakeLists.txt

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/Disassembler/CMakeLists.txt`
- Purpose: builds the SPARC MC disassembler library.
- Important configuration: creates `LLVMSparcDisassembler` from `SparcDisassembler.cpp`.
- Dependencies/integration: links `MCDisassembler`, `MC`, `SparcInfo`, and `Support`, and adds the library to the `Sparc` component.
- Study notes: minimal build file; most behavior is table-driven from generated decoder tables.
