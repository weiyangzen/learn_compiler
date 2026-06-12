# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/Analysis/OpenACCSupport.h

## Purpose
Defines an extensible analysis interface for OpenACC passes. It lets pipelines register custom support behavior for variable naming, recipe naming, diagnostics, remarks, symbol/value legality, and GPU module management.

## Important APIs/data structures
`OpenACCSupportTraits::Concept` declares the virtual interface. `OpenACCSupportTraits::Model<ImplT>` type-erases concrete implementations and uses SFINAE to fall back to default OpenACC utility functions for optional methods. `OpenACCSupport` owns the active implementation and exposes `setImplementation`, `getVariableName`, `getRecipeName`, `emitNYI`, `emitRemark`, `isValidSymbolUse`, `isValidValueUse`, and `getOrCreateGPUModule`.

## Control flow
Passes obtain the analysis with `getAnalysis<OpenACCSupport>()`. A setup pass can call `setImplementation`; later passes call wrapper methods, which dispatch to the registered model if present or to default implementations for optional hooks. The analysis is never invalidated.

## Dependencies
Depends on GPU dialect, OpenACC utility headers, remarks, values, analysis manager, LLVM detection utilities, and standard functional/memory/string facilities.

## Integration points
Integrates OpenACC passes with target- or pipeline-specific behavior without requiring every operation to expose it through MLIR interfaces. GPU module creation and legality checks connect OpenACC lowering to GPU dialect IR.

## Risks
Because the analysis is preserved forever, stale implementation state can affect later passes if a pipeline reuses it incorrectly. Required methods must exist on custom implementations, while optional fallback behavior may be too generic for specialized pipelines.

## Test/build signals
Compilation validates the concept-model signatures. Tests should cover default behavior, custom implementation dispatch, optional-method fallback, preserved-analysis behavior, and lazy remark emission.
