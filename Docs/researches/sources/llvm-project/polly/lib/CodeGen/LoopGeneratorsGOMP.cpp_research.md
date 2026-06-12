# Research: sources/llvm-project/polly/lib/CodeGen/LoopGeneratorsGOMP.cpp

## Purpose
This file implements Polly's GNU OpenMP runtime backend for generated parallel loops.

## Important APIs/data structures
The main class is `ParallelLoopGeneratorGOMP`, implementing `createCallSpawnThreads`, `deployParallelExecution`, `prepareSubFnDefinition`, `createSubFn`, `createCallGetWorkItem`, `createCallJoinThreads`, and `createCallCleanupThread`. It declares or reuses GNU OpenMP runtime functions `GOMP_parallel_loop_runtime_start`, `GOMP_loop_runtime_next`, `GOMP_parallel_end`, and `GOMP_loop_end_nowait`.

## Control flow
The caller starts a GNU runtime parallel loop, invokes the outlined subfunction for the primary thread, then joins. The subfunction extracts captured values from the shared context pointer, allocates lower/upper-bound slots, repeatedly calls `GOMP_loop_runtime_next`, loads the assigned chunk bounds, adjusts the upper bound from OpenMP `<` semantics to Polly's `<=` loop helper, emits a scalar loop for that chunk, and calls cleanup before returning.

## Dependencies
It depends on `LoopGenerators.h` infrastructure, LLVM IR modules/builders, and the GNU OpenMP runtime ABI. It uses `PollyScheduling` and `PollyChunkSize` only to warn because this backend only supports runtime scheduling and default chunk size.

## Integration points
`IslNodeBuilder::createForParallel` chooses this backend when `-polly-omp-backend=GNU`. The created subfunction is later filled with statement code by `IslNodeBuilder` after value remapping.

## Risks
The ABI declarations must match libgomp. The backend ignores user scheduling/chunk-size requests except for warnings, which can surprise users comparing behavior with the KMP backend. DominatorTree and LoopInfo are initially hand-built and not verified in this file. Bound conversion between `<` and `<=` is an off-by-one risk.

## Test/build signals
Tests should cover GOMP symbol emission, runtime chunk iteration, generated subfunction signature, correct handling of empty and single-chunk loops, and warning behavior for unsupported scheduling options. Link tests need libgomp availability.
