# Research: sources/valgrind/dhat/dh_main.c

## Purpose

`dh_main.c` is the core implementation of Valgrind's DHAT tool. It replaces client allocation APIs, instruments memory reads and writes in heap mode, records per-allocation and per-program-point statistics, handles DHAT client requests, and writes the final DHAT JSON profile consumed by the browser viewer.

## Important APIs/data structures

- `ProfileKind` selects `Heap`, `Copy`, or `AdHoc` mode from `--mode=...`.
- `Block` tracks a live heap allocation: payload address, requested size, allocation `ExeContext`, allocation instruction count, read/write byte counts, and optional per-byte access histogram.
- `interval_tree` is a Valgrind `WordFM` keyed by `Block*` with an overlap comparator, so an arbitrary address can locate its containing allocation.
- `PPInfo` aggregates statistics by allocation program point: totals, current live bytes/blocks, peak values, values at global max, lifetimes, access counts, and optional merged histogram.
- `ppinfo` maps `ExeContext*` to `PPInfo*`.
- Replacement callbacks such as `dh_malloc`, `dh_free`, `dh_realloc`, and `dh_malloc_usable_size` are registered through `VG_(needs_malloc_replacement)`.
- Instrumentation helpers `dh_handle_read`, `dh_handle_write`, `add_counter_update`, `addMemEvent`, and `dh_instrument` insert VEX IR dirty calls and instruction counters.
- Client request handling recognizes `VG_USERREQ__DHAT_AD_HOC_EVENT`, `VG_USERREQ__DHAT_HISTOGRAM_MEMORY`, and internal `_VG_USERREQ__DHAT_COPY`.

## Control flow

Startup enters `dh_pre_clo_init`, registers tool metadata, command-line processing, client requests, malloc replacements, and initializes `interval_tree` and `ppinfo`. `dh_post_clo_init` enables syscall/client memory tracking only for heap mode.

Allocation wrappers call `new_block`, which performs real client allocation and, in heap mode, creates a `Block`, records an allocation context, installs the block in the interval tree, and updates `PPInfo` via `intro_Block`. Frees call `die_block`, validate that the pointer is the block start, retire stats into `PPInfo`, remove the block, and release histogram metadata. Realloc uses `renew_block`; shrinking updates metadata in place, while growth allocates/copies/frees and reinserts the existing `Block`.

For heap memory references, `dh_instrument` scans each IRSB. It counts `Ist_IMark` instructions, flushes instruction-count updates before exits/end, and adds guarded dirty calls for loads, stores, dirty helpers, CAS, and LL/SC events. The helper path skips likely stack accesses by comparing addresses against the stack pointer/red-zone window.

At finalization, `dh_fini` checks for the last peak, retires still-live heap blocks without reducing current live counts, creates a frame table, expands `--dhat-out-file`, serializes global metadata, all `PPInfo` records, frame strings, and prints summary/hint text.

## Dependencies

This file depends heavily on Valgrind public tool headers for allocation replacement, VEX IR construction, command-line handling, client requests, stack-frame description, file I/O, and `WordFM`. It includes `dhat.h` for DHAT-specific client request codes. The emitted file schema is coupled to `dh_view.js` and `dh_test.js`.

## Integration points

- `dh_replace_strmem.c` uses the internal copy client request that this file handles in copy mode.
- Public user macros in `dhat.h` map directly to cases in `dh_handle_client_request`.
- `dh_view.js` expects `dhatFileVersion:2`, short JSON fields such as `pps`, `ftbl`, `tb`, `tbk`, `rb`, `wb`, and run-length encoded `acc`.
- Test programs under `sources/valgrind/dhat/tests` exercise heap allocations, copy mode, ad-hoc events, signal/syscall memory writes, and user-requested histograms.
- Valgrind's build system discovers this file through the DHAT tool build configuration outside the assigned subset.

## Risks

The interval tree requires nonzero, nonoverlapping blocks; zero-byte allocations are normalized to one byte to preserve that invariant. Histogram handling is intentionally disabled after realloc resize because preserving per-byte history across size changes is complex. Access accounting for large dirty helpers is approximate, and syscall non-instruction access assumes no access spans heap block boundaries. JSON writing is manual, so escaping correctness and field/schema drift are important. Peak tracking is optimized away from every allocation by `check_for_peak`, which makes equality-at-peak behavior subtle.

## Test/build signals

Expected signals include successful Valgrind tool build, DHAT regression tests under `sources/valgrind/dhat/tests`, and viewer tests that load DHAT JSON from this writer. Runtime assertions validate `WordFM` lookup invariants, per-PP counters, and impossible duplicate-location cases indirectly through viewer behavior. `VG_(clo_stats)` can print finder cache hit/miss diagnostics.
