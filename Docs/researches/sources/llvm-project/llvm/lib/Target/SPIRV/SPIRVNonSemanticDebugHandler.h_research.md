# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVNonSemanticDebugHandler.h

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVNonSemanticDebugHandler.h`
- Purpose: declares the `DebugHandlerBase` subclass responsible for SPIR-V non-semantic debug emission and documents the intended `AsmPrinter` call sequence.
- Important symbols: `CompileUnitInfo`, `CompileUnits`, `BasicTypes`, `PointerTypes`, `I32ConstantCache`, `FileStringRegs`, `BasicTypeNameRegs`, and the public entry points `beginModule`, `emitNonSemanticDebugStrings`, `prepareModuleOutput`, `emitNonSemanticGlobalDebugInfo`.
- Dependencies: includes SPIR-V base info, module analysis, LLVM debug metadata, MC types, and relies on `SPIRVSubtarget`/`AsmPrinter`.
- Integration role: the header is explicit that module-level emission is driven externally from `SPIRVAsmPrinter::outputModuleSections()` and `outputDebugSourceAndStrings()`, not through normal `endModule()` callbacks.
- Risks: `beginInstruction`/`endInstruction` are overridden as no-ops because `DebugHandlerBase` captured a null `MMI` at construction time; this is a deliberate workaround that future per-function debug support must preserve or replace carefully.
- Study notes: comments are important here because they explain the architectural replacement of the older machine pass approach and the remaining TODO around `DebugFunction`/`DebugFunctionDefinition`.
