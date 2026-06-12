# Research: sources/llvm-project/openmp/runtime/src/kmp_lock.cpp

## Purpose
Implements OpenMP runtime lock algorithms, nested lock behavior, user-lock allocation, dynamic lock dispatch, consistency-check diagnostics, instrumentation hooks, and lock cleanup. It supports several lock families selected by build configuration and runtime policy: test-and-set, futex, ticket, queuing, adaptive/RTM, and DRDPA ticket locks.

## Important APIs/Data Structures
- Validation and tuning: `__kmp_validate_locks`, `__kmp_spin_backoff`, `__kmp_spin_backoff_params`, and timestamp/backoff helpers.
- Lock-family operations follow a common pattern: `__kmp_init_*_lock`, `__kmp_acquire_*_lock`, `__kmp_test_*_lock`, `__kmp_release_*_lock`, `__kmp_destroy_*_lock`, plus nested and `_with_checks` variants.
- TAS locks use `kmp_tas_lock_t::lk.poll` and optional `depth_locked`; futex locks add Linux futex wait/wake semantics; ticket locks use `next_ticket` and `now_serving`; queuing locks use `head_id`, `tail_id`, per-thread `th_spin_here`, and `th_next_waiting`; DRDPA locks use a dynamically resized array of polling counters.
- Dynamic lock builds use `kmp_dyna_lock_t`, direct/indirect tags, `__kmp_direct_*` jump tables, `__kmp_indirect_*` jump tables, `kmp_indirect_lock_t`, and `kmp_indirect_lock_table_t`.
- Non-dynamic builds use global user-lock function pointers such as `__kmp_acquire_user_lock_with_checks_`, `__kmp_release_user_lock_with_checks_`, and accessor pointers for source locations and flags.
- User-lock storage uses `__kmp_user_lock_table`, `__kmp_lock_pool`, `__kmp_lock_blocks`, and, for indirect dynamic locks, `__kmp_i_lock_table` and per-type pools.

## Control Flow
Each lock family implements acquire/test/release/destroy, then wraps those functions with consistency checks that call `KMP_FATAL` on wrong OpenMP API usage. Simple locks acquire once and release once; nested locks track owner and `depth_locked`, returning `KMP_LOCK_ACQUIRED_NEXT`, `KMP_LOCK_ACQUIRED_FIRST`, `KMP_LOCK_STILL_HELD`, or `KMP_LOCK_RELEASED` as appropriate.

TAS spins on an atomic compare-store with backoff. Futex locks combine a busy owner code with a wait bit and use `syscall(__NR_futex)` to sleep/wake. Ticket locks increment a ticket and wait for `now_serving`. Queuing locks maintain a linked queue through runtime thread fields and hand off by clearing the next thread's spin flag. Adaptive/RTM paths attempt transactional execution and fall back to queuing or spin locks. DRDPA locks allocate tickets but poll distributed counters, resizing the polling area under under-subscription or oversubscription.

Dynamic-lock initialization sets dispatch tables based on consistency checking, initializes direct/indirect tables once, and chooses indirect storage when lock type or ABI size requires it. Allocation and cleanup are serialized by `__kmp_global_lock`. Non-dynamic builds set one family of global function pointers with `__kmp_set_user_lock_vptrs`, then allocate user lock objects through a table and optional block allocator.

## Dependencies
- Includes `kmp.h`, `kmp_i18n.h`, `kmp_io.h`, `kmp_itt.h`, `kmp_lock.h`, `kmp_wait_release.h`, and `kmp_wrapper_getpid.h`.
- Uses runtime atomics, memory barriers, wait/yield macros, backoff configuration, thread/team state, global lock, allocation helpers, and diagnostics.
- Linux futex support depends on `sys/syscall.h`, `unistd.h`, `__NR_futex`, `FUTEX_WAIT`, and `FUTEX_WAKE`.
- TSX/RTM and HLE paths depend on architecture intrinsics or inline assembly and CPU feature flags.

## Integration Points
- Implements the backend for OpenMP lock APIs such as set, unset, test, init, destroy, and nested variants through function pointers and dispatch tables.
- Uses `kmp_i18n.cpp` diagnostics for consistency-check failures and cleanup warnings.
- Uses `kmp_itt.h` macros to report synchronization prepare/acquire/release events around lock operations.
- Queuing locks share per-thread fields with the runtime scheduler and wait code.
- Cleanup integrates with runtime shutdown, warning about user locks that were not destroyed when consistency checking and source locations are available.

## Risks
- Lock algorithms rely on exact memory ordering. Reordering writes to queue fields, DRDPA `polls`/`mask`, owner fields, or spin flags can cause deadlock or out-of-bounds polling.
- The ABI size of `omp_lock_t` drives direct versus indirect storage; changes can break binary compatibility or lock lookup.
- Consistency-check and non-check dispatch tables must remain aligned with lock tags and lock families.
- Adaptive/RTM behavior depends on CPU feature detection; using RTM paths on unsupported hardware must fall back cleanly.
- Cleanup handles live, destroyed, pooled, block-allocated, and indirect locks; incorrect classification risks leaks, double frees, or missed warnings.

## Test/Build Signals
- Build signals include configurations with and without `KMP_USE_DYNAMIC_LOCK`, `KMP_USE_FUTEX`, `KMP_USE_ADAPTIVE_LOCKS`, and `KMP_USE_TSX`.
- Runtime tests should cover simple and nested acquire/test/release for each enabled lock kind, consistency-check fatal paths, repeated allocation/free, critical-section lock flags, and shutdown cleanup warnings.
- Stress signals include high-contention queuing and ticket locks, oversubscription yield behavior, DRDPA polling-area reconfiguration, futex sleep/wake, and transactional fallback on systems with and without RTM.
