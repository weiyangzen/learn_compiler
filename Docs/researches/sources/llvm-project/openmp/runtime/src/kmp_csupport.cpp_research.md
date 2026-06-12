# Research: sources/llvm-project/openmp/runtime/src/kmp_csupport.cpp

## Purpose

`kmp_csupport.cpp` implements a large part of the C-facing OpenMP runtime ABI used by compiler-generated code and C-style OpenMP library entry points. It bridges outlined OpenMP constructs to internal runtime operations for startup/shutdown, thread queries, parallel and teams regions, barriers, master/masked/single/ordered constructs, critical regions, user locks, reductions, copyprivate, doacross dependencies, memory allocation, target offload state, pause, errors, and OMPT scope events.

## Important APIs/Data Structures

Major exported entry points include `__kmpc_begin`, `__kmpc_end`, `__kmpc_global_thread_num`, `__kmpc_fork_call`, `__kmpc_fork_call_if`, `__kmpc_fork_teams`, `__kmpc_serialized_parallel`, `__kmpc_end_serialized_parallel`, `__kmpc_flush`, `__kmpc_barrier`, `__kmpc_master`, `__kmpc_masked`, `__kmpc_ordered`, `__kmpc_critical`, `__kmpc_critical_with_hint`, lock init/set/test/unset/destroy variants, `__kmpc_reduce*`, `__kmpc_copyprivate*`, `__kmpc_doacross_*`, OpenMP 5.1 allocator functions, `__kmpc_error`, and `__kmpc_scope`/`__kmpc_end_scope`.

Important data structures used from runtime headers include `ident_t`, `kmp_info_t`, `kmp_team_t`, `kmp_task_team_t`, `kmp_critical_name`, `kmp_user_lock_p`, dynamic lock tags/sequences, `dispatch_shared_info_t`, `kmp_disp_t`, `kmp_dim`, OMPT task/team/frame records, and reduction-method encodings.

## Control Flow

Startup routines optionally initialize or shut down the runtime based on environment and platform/tooling state. Forking APIs capture variadic shared-variable pointers, set OMPT frames/return addresses, call `__kmp_fork_call`, and join with `__kmp_join_call`; conditional parallel regions either fork or run through serialized parallel setup and direct microtask invocation.

Synchronization APIs validate GTIDs, lazily initialize parallel state, resume from soft pause, run consistency checks, emit optional OMPT/ITT callbacks, and dispatch to internal barriers, ordered handlers, single/master state machines, or lock operations. Critical and lock operations have separate paths for dynamic locks and fixed lock implementations, with fast inlined TAS/futex cases when configured.

Reduction APIs determine a packed reduction method per thread, then route through critical, empty, atomic, or tree-barrier implementations. They temporarily swap team context for teams reductions, store the chosen method in thread-local runtime state, and use matching `end_reduce` calls to release locks or split barriers.

Doacross APIs initialize per-loop dependency metadata and shared bitsets, translate multidimensional iteration vectors into collapsed bit positions, spin-wait on sink dependencies, atomically post source dependencies, and free shared/private buffers when the team completes.

## Dependencies

The file includes `omp.h`, `kmp.h`, `kmp_error.h`, `kmp_i18n.h`, `kmp_itt.h`, `kmp_lock.h`, `kmp_stats.h`, `kmp_utils.h`, and `ompt-specific.h`. It depends on runtime globals, internal initialization, team/thread/task state, dispatch buffers, allocation helpers, error/i18n formatting, lock backends, futex syscalls on configured Linux builds, ITT notifications, OMPT callbacks, OMPD hooks, affinity helpers, and version-symbol macros.

## Integration Points

This is a central ABI integration file for compiler code generation: most `__kmpc_*` calls emitted around OpenMP constructs land here. It also implements C `ompc_*`, `kmpc_*`, and `omp_*` allocator/affinity functions that user code can call. Tooling integration is extensive through OMPT callback emission, ITT annotations, statistics timers, OMPD breakpoints, and optional symbol-version aliases for GOMP compatibility.

## Risks

Because this file sits on the ABI boundary, small signature or behavior changes can break compiler-generated code or existing binaries. Many paths are conditionally compiled, so dynamic-lock, futex, TSX, OMPT, ITT, OMPD, stats, affinity, and version-symbol builds can behave differently. Lock code has multiple fast paths where missing consistency or OMPT state updates can create subtle tool regressions. Reduction behavior depends on matching start/end calls and the stored per-thread reduction method. Doacross uses compact bitsets and spin waiting, so range calculation, overflow, and cleanup ordering are important.

## Test/Build Signals

Build coverage should include major feature matrices: OMPT on/off, dynamic locks on/off, futex/TSX availability, ITT/stat builds, OMPD, affinity-supported and unsupported, and version-symbol builds. Runtime tests should exercise parallel/serialized/teams regions, barriers, master/masked/single/ordered constructs, critical and user lock variants, reductions with and without nowait, copyprivate, doacross dependencies with positive and negative strides, allocator wrappers, target-offload state queries, pause, and user-directed warning/fatal error paths. OMPT tests should verify callback ordering and code pointer propagation.
