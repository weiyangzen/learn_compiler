# Research: sources/llvm-project/openmp/device/src/Workshare.cpp

## Purpose
This file implements OpenMP device worksharing and loop scheduling entry points, including static loop initialization, dynamic dispatch, distribute loops, and normalized loop-body callbacks.

## Important APIs/Data Structures
Key structures/classes are `DynamicScheduleTracker`, template `omptarget_nvptx_LoopSupport<T, ST>`, local `Cnt`, `ThreadDST`, and template `StaticLoopChunker<Ty>`. It exports `__kmpc_dispatch_*`, `__kmpc_for_static_init_*`, `__kmpc_distribute_static_init_*`, fini/deinit functions, and `__kmpc_*_static_loop*` callback-style APIs for 32/64-bit signed/unsigned iteration types.

## Control Flow
Static scheduling computes per-thread or per-team lower/upper bounds and strides for chunked/no-chunk schedules. Dispatch scheduling pushes a per-thread tracker, normalizes runtime/auto/ordered schedules, and uses an atomic counter for dynamic chunks. Deinit pops trackers and frees the shared tracker array when no thread still uses it. `StaticLoopChunker` executes normalized loop nests for `for`, `distribute`, and `distribute parallel for`.

## Dependencies
It depends on debug assertions, device utilities, mapping, state, synchronization, OpenMP query APIs, and allocator-backed global memory for dynamic schedule trackers.

## Integration Points
Compiler-emitted loop constructs call these KMPC interfaces. The code depends on `State.cpp` for team/thread counts and `Synchronization.cpp` for barriers around dynamic scheduling setup.

## Risks
Dynamic tracker allocation is global-memory based and synchronized across the block. The file contains duplicated text in a couple of places in the viewed source, so parser/build validation is important after edits.

## Test/Build Signals
Static, dynamic, guided/runtime schedule, distribute, and combined distribute-parallel-for offload tests are the main validation signals. Wrong behavior appears as missing/duplicated iterations or hangs.
