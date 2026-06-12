# Research: sources/llvm-project/openmp/runtime/src/kmp_barrier.h

## Purpose

`kmp_barrier.h` declares allocation helpers and the `distributedBarrier` data structure used by one of the OpenMP runtime barrier algorithms. The header supplies cache-line-conscious storage for distributed barrier flags, go signals, iteration counters, sleep flags, and copied internal control variables. Its declarations are consumed by `kmp_barrier.cpp`, where the barrier algorithms and lifecycle functions are implemented.

## Important APIs/Data Structures

- `KMP_ALIGNED_ALLOCATE` and `KMP_ALIGNED_FREE` select an aligned allocation backend from `_mm_malloc`, `aligned_alloc`, `posix_memalign`, `_aligned_malloc`, or runtime internal allocation.
- `KMP_FOURLINE_ALIGN_CACHE` aligns hot distributed-barrier state to four cache lines to reduce false sharing and adjacent-line prefetch conflicts.
- `distributedBarrier::flags_s` contains per-thread/per-iteration `stillNeed` flags used during gather.
- `distributedBarrier::go_s` contains an atomic 64-bit release value for a group of waiting threads.
- `distributedBarrier::iter_s` tracks each thread's current modulo barrier iteration.
- `distributedBarrier::sleep_s` tracks whether a thread is sleeping on a distributed barrier wait location.
- Public constants `MAX_ITERS`, `MAX_GOS`, `IDEAL_GOS`, and `IDEAL_CONTENTION` bound iteration slots and go-signal fanout.
- Public members describe the current distributed-barrier topology: `num_threads`, `max_threads`, `num_gos`, `num_groups`, `threads_per_go`, `threads_per_group`, and `gos_per_group`.
- `team_icvs` stores a copied `kmp_internal_control_t` block used by ICV propagation modes.

## Control Flow

The type intentionally deletes normal construction and destruction. Callers allocate through `distributedBarrier::allocate(nThreads)`, which:

1. Allocates the `distributedBarrier` object itself with four-cache-line alignment.
2. Initializes pointer members and topology fields.
3. Computes initial go/group topology with `computeGo(nThreads)`.
4. Calls `init(nThreads)` to allocate and initialize backing arrays.

At runtime, `update_num_threads(nthr)` reinitializes for the current team size. `need_resize(new_nthr)` reports whether backing arrays are too small. Release paths in `kmp_barrier.cpp` call `go_release()` to publish the next go value and `go_reset()` or `deallocate()` when resetting or destroying state.

## Dependencies

- Includes `kmp.h` for runtime type definitions, allocation routines, cache-line constants, atomics, and team/control structures.
- Includes `kmp_i18n.h` for fatal diagnostic support, especially `KMP_FATAL(MemoryAllocFailed)`.
- Uses C library allocation APIs through platform feature macros.
- Depends on `std::atomic` via the runtime headers for `go_s::go` and `sleep_s::sleep`.

## Integration Points

- `kmp_barrier.cpp` implements `init`, `resize`, `computeGo`, `computeVarsForN`, `go_release`, `go_reset`, and `deallocate`.
- `kmp_team_t::t.b` points at a `distributedBarrier` instance when the distributed barrier pattern is selected.
- Barrier gather/release code reads and writes `flags`, `go`, `iter`, and `sleep` arrays to coordinate team threads.
- ICV propagation uses `team_icvs` under `KMP_BARRIER_ICV_PUSH`/related build modes.
- Allocation choices must align with deallocation choices because the object itself uses `KMP_ALIGNED_FREE`, while arrays use runtime internal allocation.

## Risks

- Cache-line alignment is central to correctness/performance assumptions; changing the layout can reintroduce false sharing in hot barrier loops.
- `resize` grows backing arrays to `nthr * 2`, so incorrect `max_threads` maintenance can lead to out-of-bounds accesses or stale sleep flags.
- The class has public mutable members and no constructor/destructor safety net; callers must use `allocate` and `deallocate`.
- `go_s` and `sleep_s` are atomic, but several counters/flags are volatile or ordinary fields; memory-order assumptions are completed by barriers/fences in `kmp_barrier.cpp`.
- Topology-derived values such as `threads_per_go` and `gos_per_group` must never become zero, or release/gather loops can divide incorrectly or fail to signal waiters.

## Test/Build Signals

- Builds validate that the selected aligned allocation path is available and that `distributedBarrier` declarations match `kmp_barrier.cpp`.
- Barrier tests with distributed pattern enabled should cover team-size changes, repeated fork/join, finite and infinite blocktime, and sleeping worker wakeups.
- Performance or stress tests are needed to catch cache-line contention regressions that normal correctness tests may miss.
- Sanitizer runs can expose allocation/deallocation mismatches and resize-bound errors.
- ICV propagation tests are relevant when build macros enable push/pull ICV behavior through the distributed barrier.
