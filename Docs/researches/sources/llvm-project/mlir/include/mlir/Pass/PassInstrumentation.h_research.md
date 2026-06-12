# Research: sources/llvm-project/mlir/include/mlir/Pass/PassInstrumentation.h

## Purpose
This header declares the pass instrumentation extension points used by MLIR's pass manager. Instrumentations observe pipeline, pass, pass failure, and analysis events and can also signal pass failure from instrumentation logic.

## Important APIs/Data Structures
- `PassInstrumentation` is the virtual base for instrumentation callbacks.
- `PipelineParentInfo` records the parent thread ID and parent pass for dynamically spawned pipelines.
- `PassInstrumentor` owns a collection of instrumentation objects and forwards events to them.
- `DenseMapInfo<PipelineParentInfo>` enables parent pipeline info to be used as an LLVM dense-map key.

## Control Flow
A pass manager calls `runBeforePipeline` and `runAfterPipeline` around pipeline execution, `runBeforePass`, `runAfterPass`, or `runAfterPassFailed` around individual pass execution, and `runBeforeAnalysis`/`runAfterAnalysis` when analyses are constructed. The instrumentor dispatches each event to all registered instrumentations.

## Dependencies
The header depends on MLIR support aliases, `TypeID`, optional operation names, operations, and passes. It uses an opaque `PassInstrumentorImpl` to hide collection storage and dispatch details.

## Integration Points
`PassManager` exposes `addInstrumentation` and higher-level helpers such as IR printing and timing built on this interface. `AnalysisManager` invokes analysis callbacks through the pass instrumentor. Custom tooling can implement `PassInstrumentation` for logging, validation, timing, or debugging.

## Risks
Instrumentation code runs on pass-manager execution paths and may observe concurrent pipelines. Printing module scope while multithreaded is unsafe unless the caller has disabled concurrency. `signalPassFailure` can cause a pass failure from outside the pass body, so instrumentation should use it only for real invariant violations.

## Test/Build Signals
Tests should verify callback ordering, failure callbacks, analysis callbacks, dynamic pipeline parent info, and multiple instrumentation dispatch. Build signals include pass manager instrumentation users and dense-map key compilation.
