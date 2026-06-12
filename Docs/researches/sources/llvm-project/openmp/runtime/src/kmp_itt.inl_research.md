# Research: sources/llvm-project/openmp/runtime/src/kmp_itt.inl

## Purpose
Defines the inline ITT Notify instrumentation functions declared in `kmp_itt.h`. These functions translate OpenMP runtime events into ITT domains, frames, metadata records, sync-object events, marks, thread names, and stack stitching calls.

## Important APIs/Data Structures
- `__kmp_itthash_hash` and `__kmp_itthash_find` maintain bounded domain caches keyed by source `ident_t *` and team size.
- Region/frame APIs: `__kmp_itt_region_forking`, `__kmp_itt_region_joined`, and `__kmp_itt_frame_submit`.
- Metadata APIs: `__kmp_itt_metadata_imbalance`, `__kmp_itt_metadata_loop`, and `__kmp_itt_metadata_single` lazily create the `"OMP Metadata"` domain and string handles.
- Barrier/taskwait/task APIs create synthetic sync objects from team, barrier counter, and task data addresses.
- Lock and critical APIs wrap `__itt_sync_create`, prepare, acquired, releasing, cancel, and destroy events.
- Single, ordered, thread, system-object, and stack stitching APIs map runtime state to ITT marks and helper calls.

## Control Flow
Most functions are compiled as real logic only under `USE_ITT_NOTIFY`; otherwise bodies are empty or return null. Region and barrier reporting first derive source-location-based domain names, lazily cache ITT domains, and submit frame begin/end or explicit timestamp frames. Metadata reporting double-check-locks global domain initialization with `metadata_lock`. Barrier reporting constructs a unique sync-object address from the team pointer, barrier type, and barrier counter, then emits prepare/acquired/releasing events across gather and release phases. Lock and critical helpers name objects at creation and emit state transitions around runtime lock operations.

## Dependencies
- Includes `kmp.h` and `kmp_str.h`.
- Uses globals declared in `kmp_itt.h` and defined in `kmp_itt.cpp`, plus runtime accessors such as `__kmp_thread_from_gtid`, `__kmp_team_from_gtid`, and string-location helpers.
- Uses atomic and synchronization macros such as `KMP_TEST_THEN_INC32`, `KMP_COMPARE_AND_STORE_PTR`, bootstrap locks, and `KMP_CPU_PAUSE`.
- Calls ITT Notify APIs through generated function pointers and direct wrappers from the ITT headers.

## Integration Points
- Fork/join, barrier, task, lock, ordered, and thread-management runtime paths include these inline helpers for low-overhead instrumentation.
- Dynamic lock support integrates through `KMP_EXTRACT_D_TAG`, `KMP_LOOKUP_I_LOCK`, and indirect lock objects so ITT events track the underlying lock when needed.
- OMPT and ITT are separate systems, but both observe similar synchronization and frame boundaries; this file must not perturb runtime state used by OMPT.

## Risks
- Synthetic sync-object addresses are intentionally derived from runtime object layouts; changes to team, task, or lock structures can affect ITT identity stability.
- Domain caches are capped at `KMP_MAX_FRAME_DOMAINS`; overflow silently drops new frame domains.
- Some helper paths assume valid `ident_t::psource`, current task data, or dispatch state; missing runtime state must be guarded carefully.
- Dynamic-lock pointer/tag decoding is fragile if lock encoding changes.
- Instrumentation debug printing uses a bootstrap lock; missing unlocks in debug macro use would deadlock diagnostic output.

## Test/Build Signals
- Build signals include successful inclusion from `kmp_itt.h` in release and `kmp_itt.cpp` in debug without duplicate definitions.
- Tooling signals include ITT-visible frame domains named from OpenMP source locations, metadata records with loop/single/imbalance payloads, correct barrier/taskwait sync lifetimes, and thread names.
- Stress tests should cover many unique source locations to exercise hash limits and concurrent domain creation.
