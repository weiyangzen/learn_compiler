# Research: sources/valgrind/coregrind/m_aspacemgr/aspacemgr-linux.c

## Purpose

This file is the main address-space-manager implementation for Linux, Darwin, Solaris, and FreeBSD. It records every byte of the process address space in an internal segment array, advises safe placement for client and Valgrind mappings, updates its model after mapping syscalls, manages reservations and stack growth regions, tracks translation-bearing segments, performs kernel/model sync checks, and parses each supported OS's memory-map reporting interface.

## Important APIs/Data Structures

- Central state: `static NSegment nsegments[VG_N_SEGMENTS]`, `nsegments_used`, address limits (`aspacem_minAddr`, `aspacem_maxAddr`), and search starts (`aspacem_cStart`, `aspacem_vStart`).
- Linux guard-page state: `guardpages`, `nguardpages_used`, `VG_N_GUARDS`, and `hasGuardPages` flags on segments.
- Segment inspection/debug APIs: `VG_(am_show_nsegments)`, `VG_(am_get_filename)`, `VG_(am_get_segment_starts)`, `VG_(am_find_nsegment)`, `VG_(am_find_anon_segment)`, `VG_(am_next_nsegment)`, and `VG_(am_get_anonsize_total)`.
- Validity APIs: `VG_(am_is_valid_for_client)`, `VG_(am_is_valid_for_client_or_free_or_resvn)`, `VG_(am_is_free_or_resvn)`, `VG_(am_is_valid_for_valgrind)`, and `VG_(am_addr_is_in_extensible_client_stack)`.
- Startup and advisory APIs: `VG_(am_startup)`, `VG_(am_is_valid_for_aspacem_minAddr)`, `VG_(am_get_advisory)`, and `VG_(am_get_advisory_client_simple)`.
- Notify APIs: `VG_(am_notify_client_mmap)`, `VG_(am_notify_client_shmat)`, `VG_(am_notify_mprotect)`, `VG_(am_notify_madv_guard)` on Linux, and `VG_(am_notify_munmap)`.
- Mapping helpers: fixed/floating client mappings, Valgrind anonymous/file mappings, `VG_(am_shadow_alloc)`, `VG_(am_mmap_client_heap)`, `VG_(am_munmap_client)`, `VG_(am_munmap_valgrind)`, `VG_(am_change_ownership_v_to_c)`, and `VG_(am_set_segment_hasT)`.
- Reservation/remap APIs: `VG_(am_create_reservation)`, `VG_(am_extend_into_adjacent_reservation_client)`, `VG_(am_extend_map_client)`, and `VG_(am_relocate_nooverlap_client)` where `mremap` is available.

`NSegment` is the core data structure. Segment kinds include `SkFree`, `SkAnonC`, `SkFileC`, `SkShmC`, `SkAnonV`, `SkFileV`, and `SkResvn`. The array is sorted, non-overlapping, page-aligned, and covers the entire address range, including explicit free and reservation segments.

## Control Flow

Startup initializes the segment-name table, creates one `SkFree` segment covering the full address range, computes platform-specific address limits, reserves unusable low/high ranges and a boundary page near `aspacem_vStart`, reads the kernel's current map view through `parse_procselfmaps`, adds those mappings as Valgrind-owned initial segments, allocates Linux guard-page tracking if applicable, and returns a suggested client-stack end address.

All segment modifications follow a split/replace/merge pattern. `split_nsegment_at` and `split_nsegments_lo_and_hi` create exact boundaries. `add_segment` replaces overlapped intervals, adjusts segment-name reference counts, and calls `preen_nsegments` to merge adjacent compatible segments. `sane_NSegment` and `preen_nsegments` enforce invariants.

Mapping placement uses the advise/notify idiom. `VG_(am_get_advisory)` examines a `MapRequest` and returns either a veto or an address. Fixed client mappings may overwrite client/free/reservation segments but not Valgrind segments. Hinted client mappings are accepted at the hint only if they hit free/reservation space, otherwise default first-fit search is used. Floating searches start near `aspacem_cStart` for clients and `aspacem_vStart` for Valgrind, with Solaris searching backwards to mimic its kernel layout.

After kernel mapping syscalls succeed, notify functions update `nsegments`. Client `mmap`/`shmat` notifications create `SkFileC`, `SkAnonC`, or `SkShmC` records and return whether translations must be discarded. `mprotect` changes permissions and discards translations when executable translated memory loses execute permission. `munmap` turns ranges back into `SkFree` or boundary `SkResvn` segments and removes Linux guard-page evidence.

Convenience mapping functions combine advisory, raw syscall wrappers from `aspacemgr-common.c`, result verification, and segment-table updates. Reservation functions create `SkResvn` intervals and grow adjacent client anonymous mappings into shrinkable reservations for stacks/data segments. `mremap` helpers extend or relocate client mappings while preserving metadata and creating free holes.

Sync checking calls `parse_procselfmaps` with mapping and gap callbacks. Those callbacks compare kernel mappings and gaps with Valgrind's segment model, allowing platform-specific slop for execute/read permissions and dev/inode/offset quirks. On mismatch, they print both views and report failure.

## Dependencies

The file intentionally includes only `priv_aspacemgr.h` and `config.h`. It depends on common aspacemgr helpers for raw syscalls, segment-name management, filename resolution, and fatal handling. It also depends on platform virtual-kernel interfaces, page-size/alignment macros, debug logging, options such as `VG_(clo_sanity_level)`, `VG_(clo_aspacem_minAddr)`, `VG_(clo_max_guard_pages)`, and on OS-specific map sources: `/proc/self/maps` on Linux, Mach VM region APIs on Darwin, `KERN_PROC_VMMAP` sysctl on FreeBSD, and `/proc/self/xmap` plus `/proc/self/rmap` on Solaris.

## Integration Points

Syscall wrappers for `mmap`, `munmap`, `mprotect`, `shmat`, `mremap`, `brk`, and stack growth consult this manager for placement and notify it after success. The translation subsystem uses `hasT` and returned `need_discard` flags to invalidate code when mappings are overwritten or permissions change. Memory diagnostics use segment queries through `m_addrinfo.c`. Stack setup and data segment growth use reservations and extensible-stack checks. Debug-info reading maps files as Valgrind-owned `SkFileV` segments through the floating Valgrind file helpers.

The OS-specific parsers are not just diagnostics; startup depends on them to seed the initial model of Valgrind's own already-existing mappings.

## Risks

- The segment array is fixed-size (`VG_N_SEGMENTS`), so heavy fragmentation can trigger fatal `VG_N_SEGMENTS is too low` errors.
- Direct syscalls outside the advise/notify path can desynchronize the model from the kernel; sanity level 3 is designed to catch this but is expensive.
- Platform-specific map parsers encode many kernel quirks: Linux device encoding and ARM commpage synthesis, Darwin VM tags, FreeBSD stack and host RW PT_LOAD hacks, and Solaris xmap/rmap merging.
- Guard-page tracking on Linux uses a sorted side array and sanity checks via `/proc/self/pagemap`; capacity and kernel support affect behavior.
- Mapping with `MAP_FIXED` can clobber memory if advisory checks are wrong or stale.
- Several callbacks use static global state and are explicitly not thread-safe.
- Sync checks intentionally ignore or relax some comparisons on specific platforms, so they are useful but not a proof of exact equivalence.

## Test/Build Signals

Core tests should cover startup map import, fixed/hinted/floating advisory decisions, client-vs-Valgrind ownership protection, segment splitting/merging, `mprotect` permission updates, translation-discard flags, `munmap` hole creation, file mapping metadata, shared memory mappings, Valgrind anonymous/file allocations, ownership transfer, reservations, stack/data growth into reservations, and `mremap` extension/relocation where available.

Platform signals include parsing representative `/proc/self/maps` lines on Linux, ARM commpage handling, Linux `madvise` guard install/remove, Darwin changed-segment detection, FreeBSD `KERN_PROC_VMMAP` parsing and swap-backed host RW segment handling, and Solaris xmap/rmap combination. High-sanity test runs should exercise `VG_(am_do_sync_check)` before and after mapping syscalls.
