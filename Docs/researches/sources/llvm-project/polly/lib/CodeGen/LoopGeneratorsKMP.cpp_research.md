# Research: sources/llvm-project/polly/lib/CodeGen/LoopGeneratorsKMP.cpp

## Purpose
This file implements Polly's LLVM/OpenMP `libomp` or KMP runtime backend for generated parallel loops.

## Important APIs/data structures
`ParallelLoopGeneratorKMP` implements runtime call creation for `__kmpc_fork_call`, `__kmpc_global_thread_num`, `__kmpc_push_num_threads`, `__kmpc_for_static_init_*`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_*`, and `__kmpc_dispatch_next_*`. It creates an `ident_t`-like source-location global and maps Polly scheduling enums to KMP schedule constants. The outlined function signature includes global/bound thread IDs, lower/upper bounds, stride, and shared context.

## Control flow
`deployParallelExecution` optionally pushes a requested thread count and forks the outlined function. `createSubFn` extracts captured values, stores KMP loop-control state in allocas, then chooses dynamic/guided/runtime dispatch or static scheduling. Dynamic modes initialize dispatch and loop while `dispatch_next` returns work. Static modes initialize once, clamp bounds to the adjusted upper bound, and optionally iterate chunks manually for static chunked scheduling. Each chunk is emitted as a scalar `createLoop`; static modes call `__kmpc_for_static_fini` on exit.

## Dependencies
The file depends on LLVM IR building, target pointer size through `LongType`, and the KMP runtime ABI. It shares generic packing and loop creation with `LoopGenerators.cpp`.

## Integration points
`IslNodeBuilder` selects this backend with `-polly-omp-backend=LLVM`. The generated dummy source-location global is passed to all KMP runtime calls.

## Risks
KMP ABI types and schedule numeric values must remain compatible with the runtime. The code has distinct 32-bit and 64-bit entry points based on `LongType`; mismatches affect correctness. The shared-context function signature is vararg-compatible only through the runtime call setup. Manual CFG/analysis construction is noted as not verified.

## Test/build signals
Signals include IR tests for each scheduling mode, chunk-size zero producing static non-chunked behavior, 32-bit vs 64-bit runtime symbol selection, thread-count push calls, source-location global creation, and successful linking/running against LLVM OpenMP.
