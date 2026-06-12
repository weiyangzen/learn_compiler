# Research: sources/llvm-project/openmp/runtime/src/kmp.h

## Purpose

`kmp.h` is the main internal declaration header for the LLVM OpenMP host runtime. It aggregates platform configuration, runtime-wide constants, core type definitions, global state declarations, and entrypoint prototypes used across the `openmp/runtime/src` implementation. It is not a narrow API header: it binds together scheduling, fork/join, tasking, affinity, barriers, memory allocators, threadprivate storage, target-offload hooks, hidden helper threads, debugging, OMPT/OMPD, and low-level thread suspension.

The file also duplicates selected public `omp.h` types when `omp.h` is not included, so internal runtime code can use OpenMP schedule, allocator, memory-space, and affinity-handle types without including the public header. Many declarations are guarded by compile-time feature macros from `kmp_config.h` and `kmp_os.h`, so the exposed surface changes by OS, architecture, and enabled runtime features.

## Important APIs and Data Structures

- Source-location and compiler metadata: `ident_t` stores compiler-provided construct location, flags such as barrier/worksharing markers, atomic hints, and encoded OpenMP spec version. The compiler-facing `__kmpc_*` interfaces generally receive `ident_t *loc` plus a global thread id.
- Scheduling enums and helpers: `kmp_sched_t` mirrors public schedule kinds, while internal `sched_type` enumerates static, dynamic, guided, ordered, nomerge, distribute, SIMD, monotonic, and nonmonotonic variants. `kmp_r_sched_t` packs runtime schedule and chunk. Inline helpers apply or strip monotonic modifiers between public and internal representations.
- Affinity model: `KMPAffinity` abstracts native OS and optional hwloc affinity APIs. Its nested `Mask` class defines virtual mask operations used through macros such as `KMP_CPU_SET`, `KMP_CPU_ALLOC`, and `__kmp_set_system_affinity`. `kmp_affinity_t`, `kmp_affinity_ids_t`, and `kmp_affinity_attrs_t` store parsed affinity policy, topology ids, core-type/core-efficiency attributes, and OS-id masks.
- Memory management types: duplicated OpenMP allocator and memory-space handles feed `kmp_memspace_t` and `kmp_allocator_t`. Exported/internal functions include `__kmpc_init_allocator`, `__kmpc_alloc`, `__kmp_alloc`, `__kmp_get_devices_memspace`, and target memory initialization/finalization hooks.
- Dispatch state: `dispatch_private_info32_t`, `dispatch_private_info64_t`, `dispatch_private_info_t`, `dispatch_shared_info_t`, and `kmp_disp_t` hold loop bounds, chunk counters, ordered/doacross state, static-steal locks, weighted-iteration metadata, and per-thread dispatch buffers for `__kmpc_dispatch_*`.
- Barrier state: `kmp_bstate_t`, `kmp_balign_t`, `kmp_balign_team_t`, `barrier_type`, `kmp_bar_pat_e`, and related constants describe per-thread and per-team barrier flags, arrival/go states, hierarchy parentage, branch parameters, and plain/forkjoin/reduction barrier variants.
- Internal control variables: `kmp_internal_control_t` stores per-task/per-thread ICVs such as dynamic mode, blocktime, requested thread count, thread limit, max active levels, runtime schedule, proc bind, and default device. Accessor macros read and write these through the current task.
- Tasking model: `kmp_task_t` is the compiler-visible task payload; `kmp_taskdata_t` is the runtime header allocated immediately before it. `kmp_tasking_flags_t`, `kmp_taskgroup_t`, dependency structures (`kmp_depend_info_t`, `kmp_depnode_t`, `kmp_dephash_t`), `kmp_thread_data_t`, and `kmp_task_team_t` define task state, deques, dependency graphs, taskgroups, detachable completion events, priority queues, target data, and optional taskgraph metadata.
- Thread/team/root descriptors: `kmp_info_t` wraps `kmp_base_info_t` for a runtime thread, including OS thread descriptor, team/root links, dispatch, affinity, allocator, current task, barrier state, suspend primitives, and contention-group roots. `kmp_team_t` wraps `kmp_base_team_t`, including team barriers, task teams, thread arrays, argv storage, ICV stacks, cancellation, copyprivate data, distributed barrier data, and nested thread settings. `kmp_root_t` tracks an initial/root thread, hot team, begin lock, active region counters, and root-level affinity assignment.
- Global state declarations: the header declares initialization flags, locks, pools, `__kmp_threads`, `__kmp_root`, default scheduling/stack/blocktime settings, processor/thread limits, yield/backoff controls, debug buffers, barrier algorithms, tasking mode, target-offload mode, pause state, and hidden helper thread state.
- Exported runtime entrypoints: prototypes cover initialization/shutdown, fork/join (`__kmp_fork_call`, `__kmp_join_call`, `__kmpc_fork_teams`), dispatch, barriers, reductions, task allocation/execution, task waits/groups/reductions, threadprivate storage, public `kmpc_*` controls, affinity format/capture/display, allocator APIs, target offload status, pause-resource support, error/scope directives, and low-level wait/resume templates.
- Utility C++ helpers: `kmp_safe_raii_file_t` wraps `FILE *` with automatic close and fatal diagnostics; `kmp_convert`/`__kmp_type_convert` provide assert-checked integral conversions across signedness and width.

## Control Flow

Runtime startup is represented by staged initialization declarations: `__kmp_serial_initialize`, `__kmp_middle_initialize`, `__kmp_parallel_initialize`, `__kmp_runtime_initialize`, platform common initialization, suspend initialization, optional monitor creation, affinity initialization, and hidden helper initialization. Global flags such as `__kmp_init_serial`, `__kmp_init_middle`, `__kmp_init_parallel`, and locks such as `__kmp_initz_lock` coordinate those phases.

Parallel-region flow runs through a registered root and thread descriptors. The compiler calls a `__kmpc_*` fork entry with `ident_t`, argument count, and outlined microtask. Internally, `__kmp_fork_call` allocates or reuses `kmp_team_t`/`kmp_info_t` structures, copies or pushes ICVs, configures dispatch and affinity state, and arranges worker invocation through `launch_t`/microtask callbacks. Region exit reaches `__kmp_join_call`, barriers, task-team synchronization, hot-team preservation or pool return, and restoration of parent thread/team state.

Worksharing loops are controlled by the dispatch path. `__kmpc_dispatch_init_*` initializes per-thread `dispatch_private_info_t` and team-shared `dispatch_shared_info_t` with normalized schedule kinds, loop bounds, chunk parameters, and flags. Repeated `__kmpc_dispatch_next_*` calls advance shared iteration/chunk counters, update ordered/doacross state, and hand chunks back to workers until the loop is complete. Static-steal and weighted-iteration support add locks and hybrid-core metadata when enabled.

Barrier flow uses a typed barrier (`bs_plain_barrier`, `bs_forkjoin_barrier`, or `bs_reduction_barrier`) plus configured gather/release patterns. Per-thread `kmp_bstate_t` records arrival/go flags and hierarchy links; per-team `kmp_balign_team_t` records team arrival. Wait paths can spin, yield, sleep, suspend on typed flags, or execute available tasks while waiting, depending on blocktime, oversubscription, waitpkg/mwait support, tasking mode, and barrier type.

Task flow allocates `kmp_taskdata_t` and `kmp_task_t` as one block, sets compiler and runtime flags, links parent task/team/taskgroup/dependency data, and either executes immediately or queues into a task-team deque. Task wait and barrier code can call the templated `__kmp_execute_tasks_*` functions to drain deques while waiting on flags. Dependency flow maps compiler-provided `kmp_depend_info_t` entries into hash buckets and dependency nodes, wiring successor/predecessor counts and mutexinoutset locks before tasks become runnable.

Threadprivate flow uses common/shared/private hash tables keyed by global addresses. Registration APIs store constructors, copy constructors, destructors, vector lengths, and object sizes; per-thread lookup or cached access creates or retrieves private copies and records cache allocations for cleanup.

Pause, shutdown, and resource cleanup flow is exposed through `__kmp_pause_resource`, soft/hard resume helpers, worker/monitor reap functions, root unregistering, library unregistering, per-thread cleanup, common/threadprivate cleanup, memory-kind/target memory finalization, and runtime destruction.

## Dependencies

The header directly depends on runtime-local headers: `kmp_config.h`, `kmp_os.h`, `kmp_safe_c_api.h`, `kmp_debug.h`, `kmp_lock.h`, `kmp_version.h`, `kmp_barrier.h`, `kmp_debugger.h` when debugger support is enabled, `kmp_i18n.h`, `kmp_wrapper_malloc.h`, `ompt-internal.h` for OMPT, `ompd-specific.h` for OMPD, and `kmp_str.h`.

System and platform dependencies include standard C/C++ headers, `signal.h`, `sys/types.h`, `time.h`, `unistd.h`, `dlfcn.h`, `pthread.h`, Windows headers and types, x86 intrinsics (`xmmintrin.h`, optional `immintrin.h`/`intrin.h`, `pmmintrin.h`), inline assembly for CPUID/FPU/wait instructions, optional hwloc, and optional libomptarget callbacks.

Most behavior is shaped by compile-time macros: OS (`KMP_OS_*`), architecture (`KMP_ARCH_*`), affinity, hwloc, OMPT, OMPD, debugger, statistics, monitor, futex, fast memory, static stealing, weighted iterations, taskgraph, GOMP compatibility, libomptarget, adaptive locks, and user-level wait instruction support.

## Integration Points

Compiler-generated OpenMP code integrates through the exported `__kmpc_*` ABI declarations, including fork/join, dispatch, reductions, tasking, taskloop/taskwait/taskgroup, doacross, threadprivate, teams, scope, error directive, allocator, and target-offload status routines. The shape of structs such as `ident_t`, `kmp_task_t`, `kmp_depend_info_t`, and `kmp_dim` is ABI-sensitive because compiler code and tests may construct or pass them directly.

The public OpenMP API integrates through `ompc_*` and `kmpc_*` control functions for schedules, stack size, library mode, defaults, affinity masks, affinity formatting, display/capture affinity, and pause-resource support. Internal duplicated public enum values must remain synchronized with `omp.h`.

Runtime implementation files integrate by including this header to share the canonical definitions of thread, team, task, barrier, dispatch, affinity, and global state. Global variables declared here are defined elsewhere, so naming, type, and conditional-compilation consistency are critical.

Tooling integrates through OMPT task/thread/parallel fields, OMPD-specific includes, debugger-only counters and ids, storage-map/debug-buffer globals, and optional ITT timing/mark fields. Offload integrates through target memory spaces/allocators, target task initialization, `kmp_target_sync_cb`, target task data, and target-offload mode.

Platform integration sits behind `KMPAffinity`, OS thread/key/mutex/condition abstractions, signal handling declarations, atfork registration, thread launch/reap/terminate functions, system info/time queries, CPUID/FPU helpers, and wait/suspend/resume templates.

## Risks

- ABI drift risk is high. Several definitions duplicate public `omp.h` values or compiler-known layouts; changing enum values, struct layout, bitfield ordering, alignment, or exported prototypes can break compiler/runtime or binary compatibility.
- Concurrency risk is high. Many fields are volatile or atomic for specific synchronization protocols. Replacing volatile, atomics, padding, or cache alignment without understanding the corresponding implementation can introduce data races, lost wakeups, false sharing, or deadlocks.
- Conditional compilation risk is high. The header’s declarations vary by OS, architecture, and feature macros. A change that builds on one target can fail on Windows, WASI, AIX, PPC64, x86 without SSE, builds without affinity, builds with hwloc, OMPT/OMPD, GOMP compatibility, or libomptarget enabled.
- Bitfield and endian risk exists in task flags and dependency flags. The file has explicit big-endian layouts; adding flags must preserve total widths and semantic ordering expected by compiler and runtime code.
- Performance risk is high. Cache-line padding, field ordering, barrier constants, spin/yield defaults, static-steal structure sizes, and fast-memory free lists are tuned for hot paths. Harmless-looking layout or default changes may regress parallel, barrier, ordered, or tasking benchmarks.
- Initialization/shutdown risk is broad. Global initialization flags and locks sequence multiple subsystems. New dependencies between affinity, tasking, hidden helper threads, allocator/memkind, monitor, and target offload can create order bugs or cleanup leaks.
- Platform intrinsic risk exists around CPUID, FPU control, waitpkg/mwait, and pause implementations. These declarations are tightly coupled to compiler feature macros and target attributes.
- Header fan-out risk is severe because `kmp.h` is widely included. Adding heavyweight includes, templates, or non-inline definitions can increase build time, create circular dependencies, or violate C linkage sections.

## Test and Build Signals

Useful build signals include compiling the OpenMP runtime across representative feature sets: Linux pthread builds with and without affinity/hwloc, Windows builds, builds without OMPT/OMPD, builds with `ENABLE_LIBOMPTARGET`, and non-x86 targets when available. Because many declarations are macro-gated, single-platform compilation is not enough for confidence.

Runtime signals should cover fork/join, nested parallelism, dynamic/runtime schedules, ordered and doacross loops, reductions, cancellation, task creation/taskwait/taskgroup/dependencies, detachable or target tasks, threadprivate constructors/destructors, allocator APIs, affinity display/capture/binding, teams constructs, pause-resource calls, and shutdown/reinitialization paths.

Performance-sensitive signals include barrier and parallel-region microbenchmarks, ordered loop tests, static-steal scheduling tests, task deque/stealing stress tests, and oversubscription/blocktime behavior. Cache-aligned structure changes should be checked with both correctness tests and microbenchmarks.

Static validation signals include assertions already embedded in the header, such as `KMP_BUILD_ASSERT` checks for bitfield sizes, dispatch structure size, taskdata pointer alignment, and task-team list layout. Maintaining these checks is important when modifying layouts.

For this research pass, no build or test command was run; the file was inspected directly and this report was written from the declarations in `sources/llvm-project/openmp/runtime/src/kmp.h`.
