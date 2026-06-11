# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/WebAssemblyTargetInfo.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/WebAssemblyTargetInfo.cpp`
- Purpose: registers the `wasm32` and `wasm64` LLVM `Target` singletons.
- Important logic: `LLVMInitializeWebAssemblyTargetInfo` installs names/descriptions via `RegisterTarget`; generated instruction-map helpers are included at the bottom so CodeGen and MC can share opcode mapping routines.
- Integration/risk/study notes: the actual opcode mapping bodies are hidden in generated code, not hand-written here.
