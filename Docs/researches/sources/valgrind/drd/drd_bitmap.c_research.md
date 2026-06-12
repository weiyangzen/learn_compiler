# Research: sources/valgrind/drd/drd_bitmap.c

## Purpose
`drd_bitmap.c` implements DRD's sparse access bitmap. It records which client addresses have been read or written, checks for read/write conflicts, clears address ranges when memory is no longer relevant, and merges bitmap state during conflict-set maintenance.

## Important APIs/Data Structures
Important APIs include `DRD_(bm_module_init)`, `DRD_(bm_new)`, `DRD_(bm_access_range_load)`, `DRD_(bm_access_range_store)`, fixed-size access helpers for 1/2/4/8-byte loads and stores, `DRD_(bm_has_any_load)`, `DRD_(bm_has_any_store)`, `DRD_(bm_has_conflict_with)`, `DRD_(bm_clear)`, `DRD_(bm_merge2)`, marked-bitmap operations, `DRD_(bm_has_races)`, and statistic getters. The implementation manipulates `struct bitmap`, `struct bitmap2`, and `struct bitmap1` defined in `drd_bitmap.h`.

## Control Flow
Module initialization creates an OSet template. New bitmaps clone that template and initialize their cache. Access functions split ranges at second-level bitmap boundaries, allocate `bitmap2` nodes on demand, and set read or write bits. Query functions iterate matching second-level nodes and test bit masks. Clear functions handle partial UWord ranges, whole UWords, and trailing partial ranges. Merge and mark operations iterate OSets to combine or selectively recalculate bitmap blocks.

## Dependencies
The file depends on `drd_bitmap.h` for layout and inline helpers, `pub_drd_bitmap.h` for access-type and race-mask definitions, Valgrind OSet/malloc/memset APIs, and `drd_suppression.h` for suppressing race checks in `DRD_(bm_has_races)`.

## Integration Points
`drd_load_store.c` includes this source file directly to improve inlining, so these functions participate in the instrumentation hot path. Thread and segment code use bitmaps to represent memory accesses and conflict sets. `drd_main.c` prints bitmap creation statistics.

## Risks
The code has many address alignment and boundary assumptions; several asserts require ranges to be normalized by the address-splitting helpers. Highest-address ranges are called out as unsupported. Cache updates must remain consistent with OSet inserts/removals. `bm_equal()` and merge routines assert that callers do not pass the same bitmap twice because OSet iteration is single-cursor.

## Test/Build Signals
Useful signals are DRD race-detection tests that exercise aligned and unaligned 1/2/4/8-byte accesses, range clears, memory reuse, and conflict-set merging. `--drd-stats=yes` exposes bitmap allocation counts, and `ENABLE_DRD_CONSISTENCY_CHECKS` enables extra internal assertions.
