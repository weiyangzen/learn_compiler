# Research: sources/llvm-project/openmp/runtime/src/kmp_itt.h

## Purpose
Declares the ITT Notify instrumentation interface used by the OpenMP runtime and provides no-op macros when ITT support is not compiled. It covers high-level OpenMP constructs, synchronization events, metadata reporting, stack stitching, thread naming, and low-level spin-wait annotations.

## Important APIs/Data Structures
- Lifecycle APIs: `__kmp_itt_initialize`, `__kmp_itt_destroy`, and `__kmp_itt_reset`.
- Construct APIs include region, frame, metadata, barrier, taskwait, task, lock, critical, single, ordered, thread, system-object, and stack-stitching helpers.
- `KMP_FSYNC_PREPARE`, `KMP_FSYNC_CANCEL`, `KMP_FSYNC_ACQUIRED`, and `KMP_FSYNC_RELEASING` wrap low-level ITT sync calls.
- `KMP_FSYNC_SPIN_INIT`, `KMP_FSYNC_SPIN_PREPARE`, and `KMP_FSYNC_SPIN_ACQUIRED` delay spin-loop prepare reporting and emit optional SSC marks.
- `KMP_ITT_IGNORE` temporarily suppresses ITT object reporting around a statement.
- `kmp_itthash_entry_t` and `kmp_itthash_t` cache ITT domains for source locations and team sizes when notify support is enabled.

## Control Flow
The header primarily gates instrumentation. With `USE_ITT_BUILD`, it declares inline functions and includes ITT headers. With `USE_ITT_NOTIFY`, macros emit real ITT events or SSC assembly marks; otherwise they collapse to no-ops. In release builds, `kmp_itt.inl` is included here for inline definitions; in debug builds, those definitions are emitted by `kmp_itt.cpp`.

## Dependencies
- Includes `kmp_lock.h`, `ittnotify.h`, and `legacy/ittnotify.h` when ITT build support is enabled.
- Uses runtime types such as `ident_t`, `kmp_user_lock_p`, `kmp_info_t`, and `kmp_int32` supplied through surrounding runtime headers.
- Build-time behavior depends heavily on `USE_ITT_BUILD`, `USE_ITT_NOTIFY`, `KMP_DEBUG`, `KMP_USE_DYNAMIC_LOCK`, OS, and architecture macros.

## Integration Points
- Synchronization code in lock, barrier, wait, task, and dispatch paths uses the declared helpers to notify external tools.
- Dynamic-lock configurations pass source locations directly for ITT lock/critical creation; non-dynamic configurations look them up through lock accessors.
- Metadata and frame domain globals are defined in `kmp_itt.cpp` and used by `kmp_itt.inl`.

## Risks
- Macro no-op behavior must preserve statement syntax and side effects; instrumentation-disabled builds should not change runtime semantics.
- Inline/non-inline split can create multiple-definition or missing-symbol problems if `KMP_DEBUG` and include paths are changed incorrectly.
- Direct ITT pointer checks avoid calling unavailable functions; adding calls without pointer guards can break lazy ITT loading.
- SSC inline assembly is architecture-specific and must remain tightly gated.

## Test/Build Signals
- Build matrix should include ITT disabled, ITT build-only, notify-enabled, debug, and release configurations.
- Runtime/tooling signals include visible lock, barrier, taskwait, frame, metadata, thread-name, and stack-stitch events in ITT-aware profilers, while non-ITT builds should produce no instrumentation overhead or symbols beyond no-op macros.
