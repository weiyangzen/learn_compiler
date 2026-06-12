# Research: sources/llvm-project/openmp/runtime/src/z_Linux_util.cpp

## Purpose
This file is the POSIX/Unix platform utility layer for the OpenMP runtime. It supplies OS-specific implementations for thread creation and reaping, suspension and wakeup, affinity capability detection, signal handling, timing, stack discovery, address-map probing, load balancing, and Linux hidden-helper synchronization.

## Important APIs/data structures
Key runtime entry points include `__kmp_create_worker`, `__kmp_create_monitor`, `__kmp_reap_worker`, `__kmp_reap_monitor`, `__kmp_suspend_*`, `__kmp_resume_*`, `__kmp_gtid_set_specific`, `__kmp_gtid_get_specific`, `__kmp_runtime_initialize`, `__kmp_runtime_destroy`, `__kmp_is_address_mapped`, and `__kmp_get_load_balance`. Affinity routines include `__kmp_affinity_determine_capable`, `__kmp_affinity_bind_thread`, and futex probing through `__kmp_futex_determine_capable`. Shared state includes `__kmp_init_runtime`, `__kmp_fork_count`, `__kmp_wait_cv`, `__kmp_wait_mx`, `__kmp_suspend_cond_attr`, `__kmp_suspend_mutex_attr`, and Linux hidden-helper condition variables and semaphores.

## Control flow
Runtime initialization sets process/thread timing, pthread attributes, CPU information, TLS keys, and optional ITT integration. Worker creation records the global thread id, prepares pthread attributes and stack size, starts `__kmp_launch_worker`, and falls back to root-thread setup for uber threads. Worker launch installs the thread-local gtid, binds initial affinity, copies FP state on x86, blocks signals when configured, discovers stack bounds, then enters `__kmp_launch_thread`. Monitor launch sleeps on a timed condition variable, increments the runtime time counter, and on abort terminates workers and re-raises the signal. Suspension initializes per-thread mutex/condition state, sets the flag sleeping bit, deactivates the thread while blocked, waits with optional timeout, and resume clears the sleep bit and signals the owning condition variable.

## Dependencies
The file depends on pthreads, POSIX signals, `gettimeofday`, `sysconf`, `getrusage`, `sched_yield`, platform-specific `/proc`, `sysctl`, `mach`, `loadquery`, and affinity APIs. It also depends heavily on runtime headers such as `kmp.h`, `kmp_io.h`, `kmp_wait_release.h`, affinity mask macros, atomic helpers, ITT hooks, and hidden-helper routines declared elsewhere.

## Integration points
This file is the Unix counterpart to the Windows utility files and backs shared runtime calls made by scheduler, barrier, thread-pool, affinity, OMPT/ITT, and hidden-helper subsystems. The affinity tests in this group indirectly exercise its Linux `sched_getaffinity`/`sched_setaffinity` capability path. The hidden-helper functions connect platform synchronization primitives to tasking code that expects uniform helper-thread wait/release APIs.

## Risks
Many paths are guarded by OS and architecture macros, so changes can compile only on a subset of platforms and regress others. Thread suspension and resume are race-prone because correctness depends on sleeping bits, `th_sleep_loc`, condition variables, and active-thread counters staying synchronized. Affinity mask-size discovery can fail on old kernels or constrained cpusets. `/proc` and `sysctl` parsers for address and load probing are sensitive to kernel behavior, permissions, and process churn.

## Test/build signals
Relevant signals are Unix libomp builds, Linux affinity lit tests, thread creation and barrier stress tests, signal-handling tests, and hidden-helper task tests. Build coverage should include combinations of `KMP_AFFINITY_SUPPORTED`, `KMP_USE_MONITOR`, `KMP_USE_FUTEX`, `KMP_HANDLE_SIGNALS`, and non-Linux Unix targets because large sections are conditional.
