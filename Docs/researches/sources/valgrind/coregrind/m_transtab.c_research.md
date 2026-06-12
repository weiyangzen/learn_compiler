# Research: sources/valgrind/coregrind/m_transtab.c

## Purpose

`m_transtab.c` manages Valgrind's translated-code table and code cache. It stores VEX-generated host translations, maps guest entry addresses to host code, supports direct block chaining and unchaining, discards translations when client code changes, tracks profiling/statistics, and maintains a separate small cache for unredirected translations.

## Important APIs and Data Structures

- Public entry points include `VG_(init_tt_tc)()`, `VG_(add_to_transtab)()`, `VG_(search_transtab)()`, `VG_(discard_translations)()`, `VG_(discard_translations_safely)()`, `VG_(tt_tc_do_chaining)()`, `VG_(add_to_unredir_transtab)()`, `VG_(search_unredir_transtab)()`, `VG_(print_tt_tc_stats)()`, `VG_(get_bbs_translated)()`, `VG_(get_bbs_discarded_or_dumped)()`, and `VG_(get_SB_profile)()`.
- `Sector` is the main storage unit. Each sector owns a host-code area (`tc`), a guest-entry hash table (`htt`), split translation metadata arrays (`ttC`/`ttH`), equivalence-class arrays for invalidation, and `host_extents` for host-code-address lookup.
- `TTEntryC` holds cold metadata: host code pointer, entry address, profiling counters, eclass backlinks, and chaining predecessor/successor edge lists.
- `TTEntryH` holds hot invalidation metadata: up to three guest extents and slot status (`InUse`, `Deleted`, `Empty`).
- `InEdge`, `OutEdge`, `InEdgeArr`, and `OutEdgeArr` record patched control-flow edges. Small fixed arrays avoid allocation for common cases and promote to `XArray` when needed.
- `HostExtent` maps host-code ranges back to translation-table entries for chaining patch sites.
- `VG_(tt_fast)` is a 4-way set-associative fast cache read directly by dispatch assembly.
- `UTCEntry`, `unredir_tt`, and `unredir_tc` implement the auxiliary unredirected translation cache.

## Control Flow

Initialization validates layout assumptions shared with assembly and VEX, computes sector sizes from the configured or tool-provided average translation size, clears sector state, invalidates `VG_(tt_fast)`, and initializes the unredirected cache.

Adding a translation chooses the youngest sector, allocates or recycles it if needed, copies host code into the sector's code area, obtains an empty table slot, fills the split metadata, inserts into the open-addressed hash table, optionally patches a profiling increment, invalidates the host instruction cache, records a `HostExtent`, updates the fast cache, and registers address-range equivalence classes.

Lookup hashes the guest address once, searches sectors in the adaptive `sector_search_order`, probes each sector's hash table, optionally refreshes the fast cache, and moves a successful sector one position earlier in the search order.

Discarding computes whether the requested range fits one equivalence class. Small invalidations inspect only that class plus `ECLASS_MISC`; larger invalidations scan all hot entries. Deletion unchains all incoming and outgoing patches, marks eclass and hash entries deleted, returns the slot to the empty list, notifies tools that requested superblock discard callbacks, and invalidates either one fast-cache entry or the whole fast cache.

Chaining resolves a patch address back to its owning translation via `host_extents`, asks LibVEX to patch the host jump, invalidates the modified instruction range, and records matched in/out edge metadata. Sector recycling walks all live translations, notifies tools, unchains them, resets hash/eclass/host-extent structures, and reuses the code area.

## Dependencies

This file depends on VEX chaining and profiling patch APIs (`LibVEX_Chain`, `LibVEX_UnChain`, `LibVEX_PatchProfInc`, `LibVEX_evCheckSzB`), machine architecture metadata, dispatch continuation symbols, the address-space manager for Valgrind-owned mappings, instruction-cache invalidation, core options, tool discard callbacks, the `XArray` container, and translation-table public types/constants.

## Integration Points

The dispatcher uses `VG_(tt_fast)` directly for fast lookups. The translator calls `VG_(add_to_transtab)()` after generating code and `VG_(search_transtab)()` when a block is requested. Self-modifying-code handling, breakpoints, gdbserver, and tools use discard paths. Tool interfaces receive discard notifications when `VG_(needs).superblock_discards` is set. Profiling output uses `VG_(get_SB_profile)()`, and debug/statistics code uses the counter accessors.

## Risks

Correctness depends on several duplicated indexes staying synchronized: hash table to `TTEntry`, eclass arrays to `TTEntry`, host extents to code ranges, and chaining in/out edge pairs. Lazy `Deleted` slots and never-reused host code within a sector prevent unsafe patching, but mistakes around sector recycling or `HostExtent__is_dead()` can patch stale code. The fast cache is shared with assembly and must be invalidated on every deletion/recycle path. Structure size/layout assertions are critical because dispatch assembly assumes exact field offsets. Address-range eclasses optimize common invalidations but fall back to slower scans for ranges spanning bins.

## Test and Build Signals

Build signals include successful compilation for all supported host word sizes and architectures with the layout `vg_assert`s intact. Runtime signals include stable execution with chaining enabled, no sanity failures at `--sanity-level>=4`, correct invalidation under self-modifying code and breakpoint insertion/removal, sensible `--stats` transtab counters, valid instruction-cache behavior after patching, and no stale jumps after sector recycling.
