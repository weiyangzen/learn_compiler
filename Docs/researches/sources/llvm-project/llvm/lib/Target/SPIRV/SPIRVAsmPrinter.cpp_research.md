# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVAsmPrinter.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVAsmPrinter.cpp`
- Purpose: custom `AsmPrinter` that emits SPIR-V logical module sections and function bodies as SPIR-V assembly/object-stream instructions.
- Key symbols: `SPIRVAsmPrinter`, `outputModuleSections`, `outputGlobalRequirements`, `outputEntryPoints`, `outputExecutionMode`, `outputAnnotations`, `outputFPFastMathDefaultInfo`, `emitInstruction`, `emitOpLabel`, `emitEndOfAsmFile`, `doInitialization`; state includes `ModuleSectionsEmitted`, `MAI`, `NSDebugHandler`, label tracking.
- Dependencies/integration: tightly coupled to `SPIRVModuleAnalysis`, `SPIRVMCInstLower`, `SPIRVNonSemanticDebugHandler`, target/subtarget info, MC object writer, and module metadata/attributes; it enforces SPIR-V module layout ordering explicitly rather than relying on generic asm-printer flow.
- Risks/study notes: this is a core backend file with many policy decisions: service-function hiding, final bound computation, execution mode synthesis from metadata/attrs, debug info staging, interface construction, and FP fast-math default encoding. Changes here directly affect emitted module validity and layout.
