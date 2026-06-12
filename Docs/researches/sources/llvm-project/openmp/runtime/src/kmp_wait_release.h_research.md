# Research: sources/llvm-project/openmp/runtime/src/kmp_wait_release.h

## Purpose
This header implements libomp's low-level wait/release synchronization machinery. It defines flag abstractions used by barriers and fork/join, the main spin-then-suspend wait template, release logic that wakes sleepers, optional monitor-wait support, and OMPT/OMPD hooks around synchronization state.

## Important APIs/data structures
Core types include `flag_properties`, `flag_traits<>`, `kmp_flag<>`, `kmp_flag_native<>`, `kmp_flag_atomic<>`, `kmp_flag_32<>`, `kmp_flag_64<>`, `kmp_atomic_flag_64<>`, and `kmp_flag_oncore`. Key templates are `__kmp_wait_template`, `__kmp_release_template`, and optionally `__kmp_mwait_template`. `__kmp_null_resume_wrapper()` dispatches a sleeping thread's recorded flag type to the right resume routine.

## Control flow
`__kmp_wait_template` first checks whether the flag is already released, handles cancellation and OMPT entry state, initializes spin/backoff timing, then loops while `flag->notdone_check()`. Inside the loop it may execute pending tasks, observe global shutdown, yield or spin, handle cancellation, special-case hidden helper threads, respect blocktime policy, and eventually suspend or use mwait if the flag is sleepable. On exit it updates OMPT state, stats, blocking state, and cancellation bookkeeping. `__kmp_release_template` marks the flag released, checks whether sleepers exist, and resumes each recorded waiter. `kmp_flag_oncore` adds byte-level hierarchical barrier behavior and can switch a thread to its own flag.

## Dependencies
The header includes `kmp.h`, `kmp_itt.h`, `kmp_stats.h`, and conditionally `ompt-specific.h`. It depends on many runtime primitives: atomic macros, task execution helpers, suspend/resume functions, blocktime globals, hidden-helper task globals, barrier constants, stats macros, ITT instrumentation, OMPT state/callback structures, and OMPD breakpoint state.

## Integration points
Barrier implementations, tasking, fork/join, suspend/resume, OMPT, OMPD, ITT, and stats all meet in this file. Flag classes expose `wait()`, `release()`, `suspend()`, `resume()`, `execute_tasks()`, and optional `mwait()` so higher-level synchronization can remain generic over flag storage and barrier style.

## Risks
This is concurrency-critical code: lost wakeups, stale sleep bits, incorrect memory ordering, or mismatched waiter lists can deadlock the runtime. The interaction between task execution and waiting is subtle, especially around cancellation, hidden helper threads, and final barrier spins. Feature guards such as `OMPT_SUPPORT`, `OMPD_SUPPORT`, `KMP_USE_MONITOR`, mwait, and affinity/stats alter control flow and need independent coverage.

## Test/build signals
Useful signals include OpenMP barrier, fork/join, cancellation, nested parallel, tasking, hidden-helper, and blocktime tests under active and passive wait policies. Builds should cover OMPT/OMPD enabled and disabled, monitor versus polling blocktime, debug stats, and mwait/umwait targets. Stress tests should look for hangs and missed wakeups.
