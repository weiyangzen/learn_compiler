# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCLowerPrePass.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCLowerPrePass.cpp`
- Purpose: `ModulePass` that pre-collects symbol-use information needed by MC lowering / asm printing before emission begins.
- Important symbols/config: pass `WebAssemblyMCLowerPrePass`; writes into `MachineModuleInfoWasm::MachineSymbolsUsed`.
- Dependencies/integration: requires `MachineModuleInfoWrapperPass`; iterates each `MachineFunction`, skipping debug and inline asm, then records symbol operands used by machine instructions.
- Risks/study notes: it preserves CFG and acts as a staging pass for `emitExternalDecls` in the Wasm asm printer. If it misses a symbol kind, external declaration emission can become incomplete even though codegen succeeds.
