# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareFunctions.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareFunctions.cpp`
- Purpose: module pass that mutates function signatures/calls, substitutes unsupported LLVM intrinsics, and records metadata needed to reconstruct SPIR-V-friendly typing after IR-level transformations.
- Important symbols: `SPIRVPrepareFunctionsImpl::runOnModule`, `substituteIntrinsicCalls`, `removeAggregateTypesFromSignature`, `removeAggregateTypesFromCalls`, `substituteAbortKHRCalls`, `terminateBlocksAfterTrap`, metadata helpers like `addFunctionTypeMutation`, and intrinsic lowerers such as `lowerPtrAnnotation`, `lowerFunnelShifts`, `lowerExpectAssume`.
- Dependencies: `SPIRVTargetMachine`, `SPIRVSubtarget`, `SPIRVGlobalRegistry`, LLVM IR cloning/lowering utilities, `LowerMemIntrinsics`, `IntrinsicLowering`, regex parsing for annotations, and SPIR-V builtins/intrinsics.
- Integration role: runs before IRTranslator. It ensures aggregate returns/args do not reach GlobalISel unchanged, converts some LLVM intrinsics into helper functions or SPIR-V intrinsics, and resolves environment from module metadata early.
- Risks: function/callsite mutation relies on named metadata (`spv.cloned_funcs`, `spv.mutated_callsites`) to preserve original type intent; downstream consumers must honor that metadata. Unknown intrinsic lowering is gated by AMD vendor or command-line prefix allowlist.
- Risks: `__spirv_AbortKHR` and trap handling intentionally rewrite CFG to `unreachable` because emitted SPIR-V abort ops are terminators; this can drop following IR-side cleanup instructions by design.
- Study notes: this file is the main bridge between source-level LLVM IR conventions and what the SPIR-V backend can legally represent.
