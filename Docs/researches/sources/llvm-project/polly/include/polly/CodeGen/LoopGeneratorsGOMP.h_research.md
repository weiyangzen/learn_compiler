# Research: sources/llvm-project/polly/include/polly/CodeGen/LoopGeneratorsGOMP.h

## Purpose
Declares the GNU OpenMP runtime implementation of Polly's abstract parallel loop generator.

## Important APIs/data structures
Defines final class `ParallelLoopGeneratorGOMP : ParallelLoopGenerator`. Key methods include `createCallSpawnThreads`, `deployParallelExecution`, `prepareSubFnDefinition`, `createSubFn`, `createCallJoinThreads`, `createCallGetWorkItem`, and `createCallCleanupThread`.

## Control flow
The generator creates a parallel subfunction and emits calls to GOMP-style runtime entry points to spawn workers, obtain work items, clean up worker state, and join threads. The base class handles common struct capture and loop-body orchestration.

## Dependencies
Depends on Polly IR builder, generic loop generator declarations, SCoP helpers, LLVM `SetVector`, `Value`, `Function`, `AllocaInst`, `DataLayout`, and value maps.

## Integration points
Used when Polly targets the GNU OpenMP runtime for thread-parallel loop code generation.

## Risks
Runtime call signatures and work-item conventions must match libgomp expectations. Incorrect cleanup or join placement can leak runtime state or mis-synchronize worker threads.

## Test/build signals
Validated by Polly OpenMP/GOMP codegen tests and successful linking/execution against the GNU OpenMP runtime.
