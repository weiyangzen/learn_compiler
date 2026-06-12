# Research: sources/valgrind/massif/ms_main.c

## Purpose
`ms_main.c` is the main implementation of Valgrind's Massif heap profiler. It registers Massif as a Valgrind tool, replaces allocation APIs, tracks live heap/stack/page memory, stores sampled snapshots, and writes `massif.out` files. The file supports normal heap profiling, optional stack profiling, and `--pages-as-heap` mode where mapped/brk pages are treated as heap blocks.

## Important APIs and Data Structures
- Tool registration uses `VG_(basic_tool_funcs)`, `VG_(needs_malloc_replacement)`, `VG_(needs_command_line_options)`, `VG_(needs_client_requests)`, tracking callbacks, and `VG_DETERMINE_INTERFACE_VERSION`.
- Command-line state includes `clo_heap`, `clo_heap_admin`, `clo_pages_as_heap`, `clo_stacks`, `clo_depth`, `clo_threshold`, `clo_peak_inaccuracy`, `clo_time_unit`, `clo_detailed_freq`, `clo_max_snapshots`, and `clo_massif_out_file`.
- `alloc_fns` and `ignore_fns` are `XArray` name lists used by stack filtering. Default allocation names cover C allocation functions, C++ `operator new` variants, aligned allocation, and Darwin malloc zones.
- Heap attribution is stored in `heap_xt`, an `XTree` whose node payload is a `SizeT` byte count. `filter_IPs` removes allocator frames, ignored functions, frames below main, and excess depth.
- `Snapshot` records `kind`, `time`, heap bytes, heap extra bytes, stack bytes, and an optional detailed snapshot `XTree`. `SnapshotKind` distinguishes `Normal`, `Peak`, and `Unused`.
- `HP_Chunk` is the live-block table entry: linked hash node fields, client data address, requested size, slop size, and `Xecu` allocation site. `malloc_list` is the block hash table; `HP_chunk_poolalloc` allocates metadata.

## Control Flow
- `ms_pre_clo_init` declares tool metadata, registers callbacks, installs malloc replacements, creates metadata stores, creates `heap_xt`, and initializes option lists.
- `ms_process_cmd_line_option` parses Massif options and delegates unknown options to replacement malloc handling.
- `ms_post_clo_init` validates option combinations, adjusts backtrace depth, removes Massif preload from `LD_PRELOAD` in page mode, installs stack/page tracking callbacks, initializes the snapshot array, and enables full xtree memory profiling when requested.
- Allocation wrappers (`ms_malloc`, `ms___builtin_new`, `ms_calloc`, `ms_memalign`, and aligned/vector variants) call `alloc_and_record_block`, which performs client allocation, computes slop using `VG_(cli_malloc_usable_size)`, and records the block.
- `record_block` creates an `HP_Chunk`, adds requested bytes into `heap_xt`, updates live heap totals unless the stack filtered to zero frames, and may trigger a normal snapshot.
- Deallocation wrappers call `unrecord_block`, which removes metadata, possibly records a peak snapshot before reducing totals, subtracts from `heap_xt`, and frees metadata.
- `realloc_block` handles `NULL`, zero-size behavior, bogus reallocs, in-place shrink/growth, moved growth, ignored original allocations, and XTree transfer from old to new attribution.
- `maybe_take_snapshot` enforces exponentially widening sample spacing, marks detailed snapshots according to `--detailed-freq`, records global peaks according to `--peak-inaccuracy`, and calls `cull_snapshots` when the fixed snapshot table fills.
- `cull_snapshots` repeatedly deletes the snapshot spanning the smallest neighboring time interval while preserving the first, last, and peak snapshots, then compacts the array and computes the next minimum interval.
- `ms_instrument` starts profiling at first translated code for normal heap mode and uses `ms_instrument2` to increment `guest_instrs_executed` when `--time-unit=i`.
- Finalization calls `ms_xtmemory_report`, writes snapshots through `VG_(XT_massif_open/print/close)`, and optionally prints internal counters.

## Dependencies
- Depends heavily on Valgrind public tool interfaces: basics, aspacemgr, debuginfo, hashtable, libc helpers, malloc replacement, pool allocation, stacktrace, thread state, tool interface, xarray, xtree, xtmemory, client state, and gdbserver.
- Uses VEX IR structures and helpers for instruction-count instrumentation.
- Uses Valgrind client requests `VG_USERREQ__MALLOCLIKE_BLOCK`, `VG_USERREQ__RESIZEINPLACE_BLOCK`, `VG_USERREQ__FREELIKE_BLOCK`, and `VG_USERREQ__GDB_MONITOR_COMMAND`.
- Page profiling depends on core memory-map callbacks for startup maps, `mmap`, `brk`, `mremap`, `munmap`, and page alignment macros.

## Integration Points
- Replacement malloc preloads call the registered Massif wrappers, making all allocation accounting converge through `record_block`, `unrecord_block`, and `realloc_block`.
- The Massif output format is produced through shared XTree Massif printing APIs using `Massif_Header`.
- `--xtree-memory=full` integration sends allocation/free events to `VG_(XTMemory_Full_alloc/free)` and can report live allocation blocks through `VG_(XTMemory_report)`.
- GDB monitor commands provide runtime `snapshot`, `detailed_snapshot`, `all_snapshots`, and `xtmemory` output.
- Client allocator annotations integrate custom heaps by treating MALLOCLIKE/FREELIKE blocks like heap blocks with stack traces that do not exclude the first frame.

## Risks
- Snapshot culling is intentionally lossy; small spikes can disappear if they occur between retained snapshots.
- `--ignore-fn` and `realloc` interactions are subtle because ignored original allocations must remain ignored to avoid negative totals.
- Page-as-heap mode mutates the preload environment string and assumes Valgrind preload entries are present in expected order.
- `ms_new_mem_brk` and `ms_die_mem_brk` depend on page-boundary arithmetic; off-by-one mistakes would miscount pages.
- Instruction counting injects unsynchronized updates to a global counter; this matches tool expectations but is sensitive to IR placement around exits.
- Long or inline-heavy call stacks depend on debuginfo, inline cursor behavior, and the `MAX_OVERESTIMATE` allowance.

## Test/Build Signals
- Massif tests under `sources/valgrind/massif/tests` exercise basic allocation curves, stack depth filtering, ignored functions, aligned C++ new, custom allocator client requests, snapshot culling, peak detection, zero-size allocations, pages-as-heap, and output filtering.
- Build integration is via the Massif tool makefiles outside this file; this file must compile against Valgrind's core public tool ABI and VEX IR APIs.
- Useful validation signals include stable `massif.out` snapshots, correct peak marking, no negative heap totals, expected verbose counters, and successful monitor-command output.
