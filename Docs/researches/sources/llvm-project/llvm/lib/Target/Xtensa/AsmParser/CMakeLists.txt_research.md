# Research: sources/llvm-project/llvm/lib/Target/Xtensa/AsmParser/CMakeLists.txt

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/AsmParser/CMakeLists.txt`
Build wiring for the Xtensa asm parser component. It compiles `XtensaAsmParser.cpp`, links against MC parsing infrastructure plus Xtensa descriptor/info libraries, and adds the library to the `Xtensa` LLVM component group. Study note: this file shows the parser lives purely in the MC layer and does not depend on Xtensa codegen.
