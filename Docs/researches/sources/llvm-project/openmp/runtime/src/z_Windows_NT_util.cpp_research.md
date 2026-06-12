# Research: sources/llvm-project/openmp/runtime/src/z_Windows_NT_util.cpp

## Purpose
This file is the Windows platform utility layer for the OpenMP runtime. It implements mutexes, condition variables, suspension/resume, TLS global-thread-id storage, affinity, timers, runtime initialization/destruction, worker and monitor thread lifecycle, signal handling, memory-map checks, load-balance probing, symbol lookup, and unsupported hidden-helper stubs.

## Important APIs/data structures
Important APIs include `__kmp_win32_mutex_*`, `__kmp_win32_cond_*`, `__kmp_suspend_*`, `__kmp_resume_*`, `__kmp_create_worker`, `__kmp_create_monitor`, `__kmp_reap_worker`, `__kmp_reap_monitor`, `__kmp_gtid_set_specific`, `__kmp_gtid_get_specific`, `__kmp_affinity_bind_thread`, `__kmp_affinity_determine_capable`, `__kmp_read_system_info`, `__kmp_runtime_initialize`, `__kmp_runtime_destroy`, `__kmp_get_load_balance`, and `__kmp_lookup_symbol`. Data structures include Windows `CRITICAL_SECTION`, manual-reset event based `kmp_win32_cond_t`, `GROUP_AFFINITY`, process/thread information records for `NtQuerySystemInformation`, and runtime `kmp_info_t` thread descriptors.

## Control flow
Runtime initialization pins the dynamic library when needed, initializes the global critical section, queries CPU and system information, configures TLS behavior, and loads Windows APIs used by affinity and load balancing. Worker creation either duplicates the current root thread handle or creates a Windows thread with reserved stack size; worker launch initializes TLS, ITT naming, FP control state, affinity, and enters `__kmp_launch_thread`. The custom condition variable tracks waiters, release counts, and generations around a manual-reset event. Suspension sets the flag sleeping bit and blocks through the condition variable; resume validates the sleeping location, clears the bit, and broadcasts. Monitor creation starts an event-driven monitor unless max blocktime makes it unnecessary, and reaping signals the event then waits for shutdown.

## Dependencies
The file depends on Win32 APIs including `CreateThread`, `CreateEvent`, `WaitForSingleObject`, `SetEvent`, `ResetEvent`, `TlsSetValue`, `TlsGetValue`, `QueryPerformanceCounter`, `VirtualQuery`, `CloseHandle`, `EnumProcessModules`, and optional group-affinity functions. It also uses runtime headers, atomic macros, ITT hooks, signal emulation, and the `NtQuerySystemInformation` declaration block defined at the top of the file.

## Integration points
This is the Windows counterpart to the Unix utility implementation and provides the same shared runtime surface to scheduling, barriers, affinity parsing, thread pools, OMPT/ITT, and load-balance logic. It also links to the Windows assembly/C++ atomic and microtask helpers in `z_Windows_NT-586_asm.asm` and `z_Windows_NT-586_util.cpp`.

## Risks
The manual-reset event condition-variable emulation is race-sensitive and depends on correct generation accounting. Thread reaping must handle Windows behavior where a thread can terminate before or after runtime liveness flags change. Affinity paths diverge between single and multiple processor groups. `NtQuerySystemInformation` parsing uses undocumented structure assumptions. Hidden-helper APIs assert unsupported, so shared code must avoid them on Windows.

## Test/build signals
Windows libomp builds and execution of parallel-region, barrier, cancellation, affinity, and OMPT tests are the main signals. Tests should cover single and multi-processor-group machines when possible, dynamic and static library modes, and configurations with `KMP_USE_MONITOR`, `KMP_GROUP_AFFINITY`, and `KMP_HANDLE_SIGNALS`.
