# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/CMakeLists.txt

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyAsmParser` component.
- Important symbols/configuration: sources are `WebAssemblyAsmParser.cpp` and `WebAssemblyAsmTypeCheck.cpp`; links against `MC`, `MCParser`, `TargetParser`, `WebAssemblyDesc`, `WebAssemblyInfo`, and `CodeGenTypes`.
- Dependencies/integration: added to the `WebAssembly` LLVM component group.
- Risks/study notes: this is purely build wiring; useful for locating ownership of assembler parsing vs. disassembly/codegen.
