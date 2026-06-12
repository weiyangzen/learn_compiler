# Research: sources/llvm-project/mlir/test/lib/Pass/TestDynamicPipeline.cpp

## Purpose
This file tests MLIR dynamic pipeline execution by parsing a pipeline string and running it on selected symbol operations or matching nested isolated operations.

## Important APIs/Data Structures
- `TestDynamicPipelinePass` is a generic `OperationPass<>` registered as `test-dynamic-pipeline`.
- Options are `run-on-nested-operations`, `run-on-parent`, `dynamic-pipeline`, and repeated `op-name`.
- It uses `parsePassPipeline`, `OpPassManager`, `runPipeline`, `SymbolOpInterface`, and dependent dialect discovery from parsed pipelines.

## Control Flow
The pass parses the pipeline for dependent dialects, then at runtime prints the target operation and pipeline. It returns on an empty pipeline, ignores non-symbol ops with a warning, filters by symbol name, builds an operation-specific pass manager, and runs on the current op, selected nested isolated ops, or deliberately on the parent when testing failure behavior.

## Dependencies
The file depends on builtin ops, pass infrastructure, and pass manager APIs.

## Integration Points
`registerTestDynamicPipelinePass()` exposes the pass for pass-manager tests that validate nested dynamic execution and failure behavior.

## Risks
Pipeline parse failures are cast to void in two places, so malformed pipelines may only surface later. `run-on-parent` expects failure and signals pass failure if the parent run unexpectedly succeeds.

## Test/Build Signals
Expected signals include stderr lines such as `Dynamic execute`, skip messages for filtered names, warnings for non-symbol operations, and pass failures when dynamic pipeline execution fails unexpectedly.
