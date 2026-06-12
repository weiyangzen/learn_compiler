# Research: sources/valgrind/memcheck/mc_leakcheck.c

## Purpose

`mc_leakcheck.c` implements Memcheck's heap leak search, leak classification, and leak reporting. It treats leak detection as graph traversal over root-set nodes and heap chunks: roots are general-purpose registers and readable client memory outside heap chunks, and heap nodes are malloc-like or mempool chunks. Edges are words that look like start pointers or interior pointers into chunks.

The file classifies heap chunks into reachable, possibly lost, definitely lost, and indirectly lost categories, then aggregates chunks into loss records keyed by allocation context and reachedness. It also supports user-facing queries for block lists and "who points at this address" searches.

## Important APIs and Data Structures

- `MC_(detect_memory_leaks)(ThreadId tid, LeakCheckParams* lcp)`: top-level leak-check entry point. It collects active chunks, scans roots, traces reachable chunks, builds lost cliques, and prints results.
- `MC_(print_block_list)(UInt loss_record_nr_from, UInt loss_record_nr_to, UInt max_blocks, UInt heuristics)`: prints concrete block addresses for loss records from the previous valid leak search.
- `MC_(who_points_at)(Addr address, SizeT szB)`: scans roots, heap chunks, and registers for pointers into a requested address range.
- `LC_Extra`: per-chunk leak-search state. It stores `state`, a mark-stack `pending` bit, the applied reachability `heuristic`, and either `indirect_szB` for clique leaders or `clique` membership for indirect leaks.
- `lc_chunks`: sorted array of `MC_Chunk*` entries participating in the current/last leak check.
- `lc_extras`: parallel array to `lc_chunks`, one `LC_Extra` per chunk.
- `lc_markstack`: depth-first traversal work stack containing indexes into `lc_chunks`.
- `lr_table`: `OSet` of `LossRecord` objects retained across leak checks so delta modes can compare current and previous results.
- `lr_array`: sorted array of `LossRecord*` used for deterministic output and later block-list printing.
- Global counters such as `MC_(bytes_leaked)`, `MC_(bytes_indirect)`, `MC_(bytes_dubious)`, `MC_(bytes_reachable)`, and matching block counters hold the last summary.
- `MC_(bytes_heuristically_reachable)` and `MC_(blocks_heuristically_reachable)` track reachable subsets caused by leak-check heuristics.

## Control Flow

The search starts by converting active malloc chunks into a sorted array with `get_sorted_array_of_active_chunks`. If mempools exist, the function includes mempool chunks and excludes ordinary malloc chunks that contain mempool chunks. `find_chunk_for` is the hot lookup helper, doing binary search in this sorted array and treating zero-sized blocks as one-byte ranges so pointers can still make them reachable.

`MC_(detect_memory_leaks)` validates page and secondary-map alignment assumptions, increments the leak-search generation, stores delta and heuristic settings, and builds `lc_chunks`. It then verifies that chunks do not overlap except for supported custom-allocation and metapool cases. Unsupported overlaps report both allocation contexts and assert, because they make graph traversal ambiguous.

The first graph pass initializes every chunk as `Unreached`, scans non-heap readable/writable client mappings through `scan_memory_root_set`, scans GP registers with `VG_(apply_to_GP_regs)`, and drains `lc_markstack` with `lc_process_markstack(-1)`. `lc_scan_memory` reads aligned pointer-sized words from valid memory, skips invalid secondary-map chunks or unreadable pages, and catches SIGSEGV/SIGBUS with a minimal setjmp/longjmp fault path. When a word points into a chunk, `lc_push_without_clique_if_a_chunk_ptr` marks the target as `Reachable` for start pointers or accepted heuristic pointers, otherwise `Possible`.

Interior-pointer heuristics run in `heuristic_reachedness`. They recognize specific allocation layouts for `std::string`, a 64-bit length prefix, `new[]` element counts, and multiple-inheritance subobject pointers. The multiple-inheritance path uses `aligned_ptr_above_page0_is_vtable_addr` to check whether candidate vtable addresses point into executable mapped-file regions.

The second graph pass handles blocks still marked `Unreached`. For each unreached chunk, `MC_(detect_memory_leaks)` pushes it as a clique leader and calls `lc_process_markstack(i)`. In clique mode, `lc_push_with_clique_if_a_chunk_ptr` marks newly discovered unreached chunks as `IndirectLeak`, assigns them to the current clique, and accumulates their sizes into the leader's `indirect_szB`. This produces direct-leak leaders and non-overlapping indirect-leak cliques.

`print_results` converts chunk states into `LossRecord` objects. It preserves previous loss-record totals for delta reporting, merges chunks by reachedness and allocation context, sorts records by total size and deterministic tie-breakers, applies `LeakCheckParams` printing/counting rules, records leak errors via `MC_(record_leak_error)`, optionally writes an xtree/callgrind-style leak report, and prints text or XML summaries.

`MC_(print_block_list)` depends on retained `lc_chunks`, `lc_extras`, `lr_table`, and `lr_array`. It refuses to print if a free happened after the stored chunk array was built, then matches chunks back to loss records and recursively prints indirect clique members. `MC_(who_points_at)` reuses the scan machinery in search mode, where `lc_scan_memory` reports pointer locations instead of pushing reachable chunks.

## Dependencies

This file depends on Valgrind core/tool facilities for address-space metadata, allocation tables, hash tables, ordered sets, signal handling, setjmp, executable contexts, messages/XML, xtree output, sorting, and register iteration. It also depends on Memcheck-local state and helpers exposed through `mc_include.h`, including malloc and mempool tables, `MC_Chunk`, `MC_Mempool`, `Reachedness`, `LossRecord`, leak-check options, leak-error recording, address description, and shadow-memory validity checks.

The implementation assumes Valgrind's address-space manager can distinguish readable client mappings, file/anonymous/shared segments, client heap mappings, and device mappings. It also assumes Memcheck VA bits can answer whether aligned words are valid without causing normal client errors.

## Integration Points

- Allocation tracking: reads `MC_(malloc_list)` and `MC_(mempool_list)` to decide which chunks are part of the leak graph.
- Error reporting: calls `MC_(record_leak_error)` for loss records and `MC_(pp_LossRecord)` for block-list output.
- Options and monitor commands: `LeakCheckParams` controls full vs summary mode, delta mode, shown leak kinds, error leak kinds, heuristic set, xtree output, and monitor-command wording.
- Address-space manager: `VG_(get_segment_starts)`, `VG_(am_find_nsegment)`, and related segment metadata define root memory ranges and vtable plausibility checks.
- Register scanning: `VG_(apply_to_GP_regs)` supplies GP register values for root-set scanning and pointer search.
- Suppression and delta state: `lr_table`, `MC_(leak_search_gen)`, and `MC_(detect_memory_leaks_last_delta_mode)` are retained beyond one call so later reporting can compare and suppress consistently.
- Debugger/monitor support: retained loss-search arrays support later `MC_(print_block_list)` calls, and `MC_(who_points_at)` supports targeted pointer diagnostics.

## Risks

- Pointer classification is heuristic and conservative. Interior pointers can turn definitely lost blocks into possible or reachable blocks, and layout heuristics can introduce false reachability.
- `find_chunk_for` relies on sorted, non-overlapping chunk ranges. Bad client `VALGRIND_MALLOCLIKE_BLOCK` use or allocator metadata overlap can force assertions.
- The scan reads client memory directly while relying on address-space and VA-bit checks. Fault catchers mitigate desynchronization, but skipped bytes can hide pointers.
- Clique assignment is intentionally non-overlapping and arbitrary in cycles or shared indirect subgraphs, so indirect leak hierarchy is useful but not canonical.
- `lr_table` persists across searches for delta output. Incorrect reset/merge behavior would affect "new", "changed", and "increased" leak reporting.
- `MC_(print_block_list)` uses retained chunk pointers only until the next free. The free-count marker is critical; bypassing it would risk stale chunk access.
- XTree event construction counts some indirect bytes in both direct-loss records and their own indirect records, so consumers must understand the event definitions.

## Test and Build Signals

Build signals are mostly compile-time and assertion based: the file depends on Valgrind/Memcheck internal types, `VGA_*` platform definitions through included headers, `VKI_PAGE_SIZE`, `SM_SIZE`, and the `LeakCheckHeuristic` enum matching `N_LEAK_CHECK_HEURISTICS`. `MC_(detect_memory_leaks)` asserts key page/secondary-map relationships before scanning.

Runtime test signals should include leak summaries for all leak categories, zero-sized allocations, mempool chunks, custom malloc-like blocks, overlapping invalid client requests, reachable-via-heuristic cases, signal-safe scanning of unreadable pages, XML output, xtree output, delta modes, suppression behavior, monitor-command `block_list`, and `who_points_at` searches. Deterministic sorting in `cmp_LossRecords` is specifically aimed at stable regression output.
