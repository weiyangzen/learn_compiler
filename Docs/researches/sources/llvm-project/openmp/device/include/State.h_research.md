# Research: sources/llvm-project/openmp/device/include/State.h

## Purpose
This header declares OpenMP device runtime state management: memory helpers, team/thread internal control variable state, environment pointers, data-environment stack handling, and typed accessors for ICV-like values.

## Important APIs/Data Structures
Important structures include `ICVStateTy`, `TeamStateTy`, `ThreadStateTy`, template `Value`, `PtrValue`, and `ValueRAII`. Extern state includes `TeamState` and `ThreadStates`. Inline state variables include `RunSchedChunk`, `ParallelTeamSize`, `HasThreadState`, `ParallelRegionFn`, and ICV wrappers `NThreads`, `Level`, `ActiveLevel`, `MaxActiveLevels`, and `RunSched`.

## Control Flow
Lookup helpers choose team state for common fast paths and allocate per-thread state lazily when thread-specific ICV modifications are allowed and needed. `ValueRAII` temporarily changes state and restores it on scope exit.

## Dependencies
It includes shared environment definitions, debug/assertion support, device utilities, and mapping. Memory helpers are implemented with allocator and shared-memory logic in `State.cpp`.

## Integration Points
Parallelism, tasking, kernel initialization, synchronization, and OpenMP query APIs all use this state layer. It is the main mechanism for preserving OpenMP ICV semantics on GPU.

## Risks
The macros omit explicit `break` statements because each case returns; any future edit can accidentally fall through to unreachable behavior. Lazy thread-state allocation is performance-sensitive and depends on correct synchronization.

## Test/Build Signals
Correct behavior is visible through OpenMP runtime queries (`omp_get_level`, `omp_get_num_threads`), nested parallel/task tests, and absence of state contamination between parallel regions.
