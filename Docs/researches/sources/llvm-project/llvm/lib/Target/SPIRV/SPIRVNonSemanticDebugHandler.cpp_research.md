# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVNonSemanticDebugHandler.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVNonSemanticDebugHandler.cpp`
- Purpose: emits `NonSemantic.Shader.DebugInfo.100` instructions directly from the SPIR-V `AsmPrinter` path instead of a separate MIR pass, with explicit control over SPIR-V section placement.
- Important symbols: `beginModule()` collects compile units, DWARF version, and referenced `DIBasicType`/pointer `DIDerivedType`; `prepareModuleOutput()` enables `SPV_KHR_non_semantic_info` and reserves the ext-inst import ID; `emitNonSemanticDebugStrings()` emits `OpString`; `emitNonSemanticGlobalDebugInfo()` emits `DebugSource`, `DebugCompilationUnit`, `DebugTypeBasic`, and `DebugTypePointer`.
- Dependencies: uses `DebugHandlerBase`, `SPIRV::ModuleAnalysisInfo`, `SPIRVSubtarget`, `addressSpaceToStorageClass`, DWARF metadata classes, and MC-layer emission (`MCInst`, `MCStreamer`).
- Integration role: this is tightly coupled to `SPIRVAsmPrinter` section ordering. Comments call out that strings must be emitted in SPIR-V section 7 and ext-inst debug records in section 10, so callers must invoke methods in the documented sequence.
- Risks: output correctness depends on prior `prepareModuleOutput()` and `emitNonSemanticDebugStrings()` calls; pointer debug emission is intentionally partial, skipping pointers without DWARF address space and using `DebugInfoNone` for non-basic pointee types, with a known validator issue for void pointers.
- Study notes: constant reuse is handled by `I32ConstantCache`; type discovery only scans debug variable records reachable from instructions, so unreferenced debug types are not emitted.
