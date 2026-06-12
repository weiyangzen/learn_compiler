# Research: sources/llvm-project/openmp/device/src/State.cpp

## Purpose
This file implements OpenMP device runtime state, including shared/global memory allocation helpers, kernel environment storage, team/thread ICV state, OpenMP query/setter functions, dynamic shared memory access, and variable sharing for generic parallel regions.

## Important APIs/Data Structures
Important data structures include `SharedMemorySmartStackTy`, `DynCGroupMemTy`, local `KernelEnvironmentPtr`, `KernelLaunchEnvironmentPtr`, global/local `TeamState`, `ThreadStates`, and shared variable storage. It implements many `omp_*` APIs plus `__kmpc_alloc_shared`, `__kmpc_free_shared`, `__kmpc_get_dynamic_shared`, `__kmpc_begin/end/get_sharing_variables`.

## Control Flow
Initialization sets up the shared-memory scratch stack on all threads and, on the initial thread, initializes dynamic cgroup memory, team state, thread-state pointers, and environment pointers. Shared allocations use per-thread scratchpad space and fall back to global allocation when full. Data environments allocate and chain per-thread state lazily. OpenMP query functions read ICVs/mapping/configuration and often return simplified device constants.

## Dependencies
It depends on shared environment layout, allocator, config, debug, interface, libc, mapping, and synchronization. It uses atomic CAS/load to initialize the `ThreadStates` array safely.

## Integration Points
Every major runtime subsystem depends on state: kernel lifecycle, parallelism, tasks, reductions, worksharing, and OpenMP user APIs.

## Risks
The shared stack requires symmetric push/pop per thread and falls back to slower global allocation. Many OpenMP APIs are simplified or TODO-backed, so unsupported features may return constants rather than full host-like semantics.

## Test/Build Signals
OpenMP API query tests, nested/task/parallel tests, dynamic shared memory use, and absence of cross-region ICV leakage validate this file indirectly.
