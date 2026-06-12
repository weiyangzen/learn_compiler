# Research: sources/llvm-project/mlir/lib/Dialect/MLProgram/Transforms/PipelineGlobalOps.cpp

## Purpose
This file implements the MLProgram globals pipelining pass. The pass removes redundant `ml_program.global_load` operations and dead overwritten `ml_program.global_store` operations within block-level control flow while conservatively invalidating knowledge across calls and nested regions.

## Important APIs/data structures
`MLProgramPipelineGlobals` derives from the generated pass base `MLProgramPipelineGlobalsPassBase`. It maintains `loadSymbolsMap` and `storeSymbolsMap`, mapping callable symbols to the global symbols they may load or store, including through nested calls. Important helpers are `getFromSymbol`, `buildGlobalMap`, and `processBlock`.

## Control Flow
`runOnOperation` first calls `buildGlobalMap` on the module. `buildGlobalMap` walks call ops, rejects value-based or unresolved callees, collects direct global loads/stores per callable, and then computes transitive load/store sets with a worklist and visited set. `processBlock` scans each block in order, reuses previous loads, drops overwritten stores, invalidates cached state for calls based on the transitive maps, recurses into regions, and erases queued redundant operations after traversal.

## Dependencies
The file depends on MLProgram pass declarations, MLProgram IR, builtin module ops, MLIR `CallOpInterface`, symbol table lookup, and LLVM dense maps/sets.

## Integration Points
The pass integrates with MLIR pass pipelines through generated MLProgram pass registration. It assumes MLProgram global load/store ops and function-like call ops are present in a module and cooperates with symbol tables for interprocedural invalidation.

## Risks
If `buildGlobalMap` fails, `runOnOperation` returns without `signalPassFailure`, so pipelines may silently skip optimization on unsupported call shapes. `processBlock` uses map indexing for call symbols, so callers depend on `buildGlobalMap` having rejected unresolved or value callees. The optimization is block-local and conservative around regions/calls; it does not model arbitrary memory effects outside MLProgram global ops.

## Test/build signals
Tests should cover repeated loads, overwritten stores, call invalidation for transitive loads/stores, recursion, nested regions, unresolved/value callees, and preservation of behavior with mutable globals. Build success depends on generated `Passes.h.inc` and linking `MLIRPass` plus `MLIRMLProgramDialect`.
