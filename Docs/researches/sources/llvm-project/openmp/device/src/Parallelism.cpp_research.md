# Research: sources/llvm-project/openmp/device/src/Parallelism.cpp

## Purpose
This file implements GPU OpenMP parallel-region execution for SPMD and generic modes, including thread count selection, outlined function invocation, worker activation, and region teardown.

## Important APIs/Data Structures
Important functions include `determineNumberOfThreads`, `invokeMicrotask`, `__kmpc_parallel_spmd`, `__kmpc_parallel_60`, `__kmpc_kernel_parallel`, `__kmpc_kernel_end_parallel`, `__kmpc_parallel_level`, and `__kmpc_global_thread_num`. `invokeMicrotask` includes generated cases from `generated_microtask_cases.gen`.

## Control Flow
Thread count is bounded by `num_threads`, ICVs, max team threads, and generic-mode warp alignment. Serialized paths handle `if(0)`, nested regions, and thread-state contexts by entering a data environment and invoking the microtask directly. SPMD parallel regions update team ICVs under RAII and barrier around user code. Generic active regions share arguments, set `ParallelRegionFn`, signal workers through barriers, and later clear shared argument storage.

## Dependencies
It depends on debug, device utilities, interface declarations, mapping, state, synchronization, and the generated microtask cases from the offload utility script.

## Integration Points
Called by compiler-emitted `__kmpc_parallel_60` lowering and by generic worker threads through `__kmpc_kernel_parallel/end_parallel`. It is tightly coupled to `Kernel.cpp` and `State.cpp`.

## Risks
Argument sharing supports a specialized fallthrough copy path for up to 16 args and a generic loop otherwise. Missing generated cases cap supported microtask arity and trap at runtime.

## Test/Build Signals
Parallel offload tests across SPMD/generic modes, `num_threads`, nested/serialized parallelism, and outlined-function argument counts validate this implementation.
