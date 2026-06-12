# Research: sources/newlib-cygwin/libgloss/or1k/sync-asm.S

## Purpose
Implements OR1K multicore query and synchronization primitives.

## Important APIs/Data Structures
Exports `or1k_has_multicore_support`, `or1k_coreid`, `or1k_numcores`, `or1k_sync_ll`, `or1k_sync_sc`, `or1k_sync_cas`, and `or1k_sync_tsl`.

## Control Flow
Multicore builds read core ID/count SPRs and use `l.lwa`/`l.swa` load-linked/store-conditional loops for atomic operations. Non-multicore builds return scalar defaults and implement non-atomic load/store/CAS equivalents. Test-and-set jumps to CAS with compare 0 and swap 1.

## Dependencies
Depends on `or1k-asm.h`, `or1k-sprs.h`, and `__OR1K_MULTICORE__` compile-time selection.

## Integration Points
Used by `_sbrk_r`, multicore initialization, and public synchronization APIs in `or1k-support.h`.

## Risks
Non-multicore fallback CAS is not atomic and should not be used for real concurrency. The `.type` for `or1k_sync_cas` names `or1k_sync_sc`, which may affect symbol metadata.

## Test/Build Signals
Build both multicore and non-multicore variants. Runtime tests should verify CAS success/failure, store-conditional failure under contention, and correct core ID/count reporting.
