# Research: sources/valgrind/coregrind/m_aspacemgr/aspacemgr-segnames.c

## Purpose
This file implements the address-space manager's segment-name string table. It replaces fixed-width segment-name storage with a compact, reference-counted table of variable-sized slots, where address-space segments store only an integer index (`fnIdx`) into the table.

## Important APIs and Data Structures
- Public module APIs are `ML_(am_segnames_init)`, `ML_(am_allocate_segname)`, `ML_(am_inc_refcount)`, `ML_(am_dec_refcount)`, `ML_(am_sane_segname)`, `ML_(am_get_segname)`, `ML_(am_segname_get_seqnr)`, and `ML_(am_show_segnames)`.
- The static `segnames[VG_TABLE_SIZE]` array is the backing store. `segnames_used`, `num_segnames`, `num_slots`, and `freeslot_chain` track current usage and free-list state.
- Each slot has four bytes of overhead before the payload index: a 15-bit refcount plus free bit for occupied slots, or a 31-bit next-free index plus free bit for free slots, and a 16-bit payload size.
- `-1` is the external sentinel for "no name"; `0` is the internal free-list end marker; valid payload indices start at `overhead`.

## Control Flow
- Initialization sets `segnames_used` to the first payload index and writes a zero-sized sentinel slot.
- Allocation first scans occupied slots for an exact string match and increments the refcount on reuse.
- If the name is new, allocation scans the free-list using first fit. A large-enough free slot is removed from the chain and reused without splitting.
- If no free slot fits, allocation appends a new slot plus a trailing sentinel, after checking the fixed table has enough remaining capacity.
- Decrementing a refcount frees a slot when the count reaches zero by converting its header to a free-list node and linking it at `freeslot_chain`.

## Dependencies
- Includes `pub_core_basics.h` for core types and `priv_aspacemgr.h` for local declarations and `aspacem_assert`.
- Uses Valgrind libc wrappers such as `VG_(strlen)`, `VG_(strcmp)`, `VG_(strcpy)`, and `VG_(debugLog)`.
- Debug output optionally references address-space display helpers through `VG_(am_show_nsegments)`.

## Integration Points
- The segment table in the address-space manager stores `fnIdx` values produced here.
- `priv_aspacemgr.h` exposes this file's functions to other `m_aspacemgr` implementation files.
- Debug dumps can use `ML_(am_segname_get_seqnr)` and `ML_(am_show_segnames)` to correlate segment records with table entries.

## Risks
- The table is fixed at one million bytes; long-lived processes with many distinct names can exhaust it and receive `-1`.
- Refcounts saturate at `0x7fff`, after which the slot can never be freed.
- Free slots are not split or coalesced, so churn with varied name lengths can fragment the table.
- Header byte layout is hand-packed and depends on careful index arithmetic around the payload pointer.

## Test and Build Signals
- Build coverage should compile the address-space manager and catch header-layout or prototype drift.
- Useful runtime signals are segment-name reuse, free-list reuse after `ML_(am_dec_refcount)`, and debug output from `ML_(am_show_segnames)`.
- Edge cases worth exercising are empty names, duplicate names, reference-count saturation behavior, exhausted table space, and `-1` no-name paths.
