# Research: sources/valgrind/coregrind/pub_core_transtab.h

## Purpose
This header defines the public core interface for Valgrind's translation table and translation cache. It exposes the fast indirect-branch lookup cache, translation-table insertion/search, invalidation, chaining, profiling, and cache statistics.

## Important APIs/Data Structures
- `FastCacheSet` is a four-way associative set of guest/host address pairs.
- `VG_(tt_fast)[VG_TT_FAST_SETS]` is the aligned fast lookup cache used by both C and handwritten dispatch assembly.
- `TRANSTAB_BOGUS_GUEST_ADDR` marks unused entries.
- `VG_TT_FAST_HASH(Addr guest)` computes architecture-specific cache indexes, accounting for instruction alignment.
- `VG_(lookupInFastCache)(Addr* host, Addr guest)` performs C-side fast lookup and partial LRU promotion.
- `VG_(init_tt_tc)`, `VG_(add_to_transtab)`, `VG_(search_transtab)`, `VG_(discard_translations)`, `VG_(print_tt_tc_stats)`, `VG_(get_bbs_translated)`, and `VG_(get_bbs_discarded_or_dumped)` manage the main translation cache.
- `SECno`, `TTEno`, `INV_SNO`, and `INV_TTE` identify sector/table entries and invalid sentinel values.
- `VG_(tt_tc_do_chaining)` patches translation chaining.
- `VG_(add_to_unredir_transtab)` and `VG_(search_unredir_transtab)` manage a small unredirected table.
- `SBProfEntry` and `VG_(get_SB_profile)` expose superblock profiling.
- `VG_(ok_to_discard_translations)` gates discard behavior.

## Control Flow
Indirect branches first consult the fast cache. Cache hits return host code addresses; hits outside way 0 promote the entry one step toward MRU. Cache misses fall back to the translation table search, and new translations are inserted through `VG_(add_to_transtab)`. Self-modifying code or invalidation paths call `VG_(discard_translations)`, and chaining can later patch direct links between translations.

## Dependencies
The header includes `pub_core_transtab_asm.h` for fast-cache constants shared with assembly, `pub_tool_transtab.h` for tool-visible translation-table types, and `libvex.h` for `VexGuestExtents`.

## Integration Points
Dispatch assembly must agree with `FastCacheSet` layout, offsets, set count, and hashing. Translation code inserts entries here; scheduler/dispatcher paths search it; code invalidation and client requests discard translations; profiling and statistics reporting query it.

## Risks
The layout of `FastCacheSet` is ABI-like for handwritten assembly. Wrong hash logic or alignment assumptions can cause severe performance regressions or incorrect dispatch. Discarding translations while chaining is active risks stale host jumps. Sector limits (`MIN_N_SECTORS`, `MAX_N_SECTORS`, defaults) affect memory use and capacity.

## Test/Build Signals
Compile-time `STATIC_ASSERT`s validate address and set sizes. Architecture builds validate hash macro coverage. Runtime signals include translation cache hit/miss behavior, indirect branch execution, self-modifying-code invalidation, translation statistics, superblock profiling, and stress workloads with many translations.
