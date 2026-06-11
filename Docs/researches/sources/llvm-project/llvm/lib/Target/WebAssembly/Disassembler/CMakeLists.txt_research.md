# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/Disassembler/CMakeLists.txt

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Disassembler/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyDisassembler` component.
- Important symbols/configuration: single source `WebAssemblyDisassembler.cpp`; links `MC`, `MCDisassembler`, `CodeGenTypes`, `WebAssemblyDesc`, and `WebAssemblyInfo`.
- Dependencies/integration: attached to the `WebAssembly` component group alongside the asm parser.
- Risks/study notes: minimal build-only file; mainly useful for scoping which target-side MC tools exist in this subset.
