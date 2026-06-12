# Research: sources/valgrind/memcheck/mc_main.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_375c34effe33_0001: lines 1-6944
- chunk_6b613019a362_0002: lines 6945-8731

## Synthesized Findings

### chunk_375c34effe33_0001 lines 1-6944

# Chunk Research: chunk_375c34effe33_0001

Source: `sources/valgrind/memcheck/mc_main.c`  
Line range: 1-6944

## Scope And Purpose

This chunk contains most of Memcheck's main runtime implementation: shadow memory for addressability and definedness, partial-byte V-bit storage, ignored address ranges, slow and fast helper paths for instrumented loads/stores, origin tracking cache infrastructure, stack/redzone helpers, memory/register event callbacks, command-line option parsing, client block management, and the first part of gdb monitor command handling.

The chunk does not contain the final part of `handle_gdb_monitor_command`, client request dispatch, profiling finalization, origin load/store helper tail, or tool setup/fini registration. Those are cross-chunk dependencies.

## APIs And Entry Points

- Shadow memory mutation/read APIs exported with `MC_`: `MC_(make_mem_noaccess)`, `MC_(make_mem_undefined_w_otag)`, `MC_(make_mem_defined)`, `MC_(copy_address_range_state)`, `MC_(check_mem_is_noaccess)`, `MC_(is_within_valid_secondary)`, `MC_(is_valid_aligned_word)`, and ignored-range queries.
- Generated-code helper APIs: `MC_(helperc_LOADV{8,16,32,64,128,256}{be,le})`, `MC_(helperc_STOREV{8,16,32,64}{be,le})`, stack redzone helpers `MC_(helperc_MAKE_STACK_UNINIT_w_o)`, `MC_(helperc_MAKE_STACK_UNINIT_no_o)`, `MC_(helperc_MAKE_STACK_UNINIT_128_no_o)`, and value-check failure helpers with or without origin tags.
- Core event callbacks in this chunk include memory checks, mmap/mprotect/startup memory creation, post-write definedness marking, register read/write tracking, and register/memory copy hooks.
- User-facing configuration is parsed by `mc_process_cmd_line_options`, with defaults for leak checking, origins, partial loads, fill bytes, ignored ranges, stacktrace retention, expensive definedness checks, and xtree leak output.
- Debugger/monitor-facing APIs begin with `handle_gdb_monitor_command`, including help, V-bit inspection, leak checking, memory painting/checking, block listing, `who_points_at`, and the start of `xb`.

## Control Flow

- Initialization flow in this chunk centers on `init_shadow_memory`: build three distinguished secondary maps, point every primary entry at noaccess, initialize auxiliary maps, and create the secondary V-bit table. Origin-cache and NIA cache initialization are defined here but invoked later outside this chunk.
- Normal instrumented memory access uses fast helpers first. The fast path checks alignment and whether the address is in the primary map via `UNALIGNED_OR_HIGH`; all-defined/all-undefined compact states return immediately. Mixed, high-address, unaligned, noaccess, or partially-defined cases fall back to `mc_LOADVn_slow`, `mc_LOADV_128_or_256_slow`, or `mc_STOREVn_slow`.
- Slow loads walk byte-by-byte, converting compact memory V+A states to expanded register V bits. If any byte is unaddressable, they optionally apply the `--partial-loads-ok` exemption for aligned partial word/vector loads, otherwise recording address errors.
- Slow stores walk byte-by-byte, convert expanded V bits back to compact V+A state, maintain secondary V-bit entries for partially-defined bytes, and record a store address error if any target byte is unaddressable.
- Range permission changes use `set_address_range_perms`, split into first partial secondary map, full secondary maps, and final partial secondary map. Full 64 KiB ranges can be represented by a distinguished map and release old concrete maps.
- Stack-pointer adjustment helpers specialize common small allocation/deallocation sizes, using direct aligned 32/64-bit secondary-map updates when possible and falling back to generic range painting otherwise. Redzone uninitialization has optimized 128-byte and 288-byte cases.
- Core memory/register callbacks call the low-level checks and translate failures into Memcheck error records through `MC_(record_*)` functions.
- Monitor commands are parsed through keyword dispatch. The chunk ends while processing `xb`, so that case's full control flow continues in the next chunk.

## State And Data Structures

- Primary shadow map: `primary_map[N_PRIMARY_MAP]` maps 64 KiB address regions to `SecMap` instances. On 32-bit it covers the full address space; on 64-bit it covers the low primary range and high addresses go through auxiliary maps.
- Secondary maps: `SecMap` stores compact two-bit V+A state as `vabits8`/`vabits16`. The distinguished maps represent all-noaccess, all-undefined, or all-defined regions and are copy-on-write.
- Auxiliary high-address map: `auxmap_L1` is a 24-entry self-organizing front cache over `auxmap_L2`, an `OSet` keyed by 64 KiB-aligned base address.
- Secondary V-bit table: `secVBitTable` stores full byte V bits for `VA_BITS2_PARTDEFINED` bytes in `SecVBitNode` groups of 16 bytes, with GC and adaptive growth via `secVBitLimit`.
- Ignored ranges: `gIgnoredAddressRanges` is a `RangeMap` storing `IARKind` values from command line or client requests.
- Origin tracking cache: `ocacheL1` is a two-way set-associative cache of 32-byte lines, backed by 4096 hashed `OSet` trees in `ocachesL2`. Lines store one origin tag per four bytes plus a descriptor mask.
- Stack origin support: `nia_to_ecu_cache` maps next-instruction addresses to depth-one ECUs for redzone origin tagging.
- Client blocks: `cgbs` is a growable array of `CGenBlock` descriptors; live handles are stable indexes, so freed slots are reused rather than compacted.
- Command-line globals under `MC_(clo_*)` define runtime behavior and are consumed by fast paths, error reporting, leak detection, and later setup/fini code.

## Dependencies

- Valgrind public tool APIs provide allocation, address-space management, OSet, RangeMap, option parsing, shadow-register access, gdbserver output, xtree support, and assertions.
- `mc_include.h` supplies Memcheck types, constants, leak enums, origin-kind constants, helper declarations, error-recording APIs, leak detector APIs, and architecture-specific origin shadow mapping declarations.
- `memcheck.h` supplies user request constants used after this chunk and client-facing ABI definitions.
- Optional hand-written assembly helpers in `mc_main_asm.c` depend on exact constants asserted in this chunk and on `primary_map` visibility through `MC_MAIN_STATIC`.
- Architecture macros (`VG_WORDSIZE`, `VGP_*`, `VGA_*`, `VGABI_N32`, Darwin version macros) change primary-map sizing, assembly helper selection, partial-load rules, and large-range warning thresholds.

## Risks And Invariants

- Compact V+A encoding is correctness-critical: code paths that write `VA_BITS2_PARTDEFINED` must also create secondary V-bit entries, while range painters must never write partial states.
- Distinguished secondary maps must never be modified in place. Fast direct stores check `!is_distinguished_sm(sm)` before writing compact state.
- High-address auxiliary map lookup can allocate on reads through `get_secmap_for_reading_high`; `maybe_get_secmap_for` exists for leak checking when allocation must be avoided.
- `UNALIGNED_OR_HIGH` encodes alignment and primary-map coverage assumptions in bit masks; comments and static assertions show this is tied to `N_PRIMARY_BITS` and assembly helpers.
- Origin cache precision is intentionally lossy: it stores at most one origin per four bytes, and comments describe known imprecision for same-word origins and some byte-register cases.
- `set_address_range_perms` frees replaced non-distinguished secondary maps and updates accounting; missed accounting or freeing distinguished maps would corrupt sanity checks.
- Partial-load suppression can hide address errors by design, but pessimizes invalid bytes to undefined to reduce false negatives.
- Monitor and command-line parsers accept user input; range-size and offset sanity limits reduce accidental huge ignored ranges but are policy heuristics rather than proof.

## Unresolved Cross-Chunk References

- `handle_gdb_monitor_command` is incomplete at line 6944; the rest of `xb`, `xtmemory`, and the function close are in the next chunk.
- Client request dispatch beginning after this chunk consumes `mc_get_or_set_vbits_for_client`, client block allocation, ignored-range mutation, mempool/leak APIs, and monitor command handling.
- Tool lifecycle registration (`mc_post_clo_init`, `mc_fini`, `mc_pre_clo_init`) is outside this chunk and determines when initialization, callbacks, and helper tables are wired into Valgrind.
- Origin load/store helpers for `MC_(helperc_b_load*)`, `MC_(helperc_b_store*)`, and SARP origin painting are partly forward-declared or referenced here but implemented later.
- Leak detector functions such as `MC_(detect_memory_leaks)`, `MC_(print_block_list)`, `MC_(who_points_at)`, and address pretty-printers are external to this chunk.


### chunk_6b613019a362_0002 lines 6945-8731

# Chunk Research: chunk_6b613019a362_0002

Source path: `sources/valgrind/memcheck/mc_main.c`
Line range: 6945-8731

## Scope

This chunk is the closing portion of Memcheck's main implementation file. It starts inside the `vbits` gdb monitor command output path, completes monitor command dispatch with `xtmemory`, then defines the complete `mc_handle_client_request` dispatcher. The second half covers optional memory profiling counters, origin-cache load/store helpers, bulk origin set/clear routines, post-command-line initialization, stats/finalization, watchpoint shadow handling, and the `mc_pre_clo_init` registration entry point that wires Memcheck into Valgrind core.

## APIs And Entry Points

- `mc_handle_client_request(ThreadId tid, UWord* arg, UWord* ret)` is the client-request callback registered later with `VG_(needs_client_requests)`. It accepts Memcheck tool requests, allocator-like block requests, mempool requests, gdb monitor commands, and address-error ignore range requests.
- Monitor command tail:
  - The visible `vbits` case prints address bytes through `gdb_xb`, reads validity bits with `mc_get_or_set_vbits_for_client`, prints `__` for unaddressable bytes, and reports an unaddressable count.
  - The `xtmemory` case parses an optional filename with `VG_(strtok_r)` and calls `MC_(xtmemory_report)(filename, False)`.
- Client request cases include memory checks, memory-state mutation, client block creation/discard, vbit get/set, leak checking and leak counters, malloc-like/custom block lifecycle, overlap-error recording, allocation alignment/size validation, mempool operations, gdb monitor command dispatch, and range-based address-error reporting enable/disable.
- Profiling API under `MC_PROFILE_MEMORY` provides `MC_(event_ctr)[MCPE_LAST]`, a local `MC_(event_ctr_name)` table, `init_prof_mem()`, and `done_prof_mem()`. Without the macro, both functions compile to no-ops.
- Origin helper API visible in this chunk:
  - `merge_origins(UInt or1, UInt or2)`.
  - `MC_(helperc_b_load1/2/4/8/16/32)(Addr a)`.
  - `MC_(helperc_b_store1/2/4/8/16/32)(Addr a, UWord d32)`.
  - `ocache_sarp_Set_Origins(Addr a, UWord len, UInt otag)` and `ocache_sarp_Clear_Origins(Addr a, UWord len)`.
- Setup/finalization API:
  - `mc_post_clo_init()` finalizes behavior after command-line parsing.
  - `print_SM_info()` and `mc_print_stats()` emit debug statistics.
  - `mc_fini(Int exitcode)` emits xtree/malloc/leak reports, warnings, profiling, and stats.
  - `mc_mark_unaddressable_for_watchpoint(PointKind kind, Bool insert, Addr addr, SizeT len)` supports core watchpoints.
  - `mc_pre_clo_init()` is the exported initialization root through `VG_DETERMINE_INTERFACE_VERSION(mc_pre_clo_init)`.

## Control Flow

`mc_handle_client_request` first rejects requests that are neither Memcheck tool requests nor the extra core-defined request IDs it explicitly supports. It then switches on `arg[0]`. Some cases set `*ret` and `break`, flowing to the final `return True`; other cases return immediately after completing side effects. Unknown accepted-looking request codes emit a user warning and return `False`.

Memory-check requests split addressability from definedness. `VG_USERREQ__CHECK_MEM_IS_ADDRESSABLE` calls `is_mem_addressable` and records an address error if needed. `VG_USERREQ__CHECK_MEM_IS_DEFINED` calls `is_mem_defined_comprehensive`, can record both value and address errors, and returns the lower failing address when both classes fail.

Leak requests build a stack-local `LeakCheckParams`. `VG_USERREQ__DO_LEAK_CHECK` maps small integer arguments to `LeakCheckMode` and `LeakCheckDeltaMode`, falling back with warnings for unknown values. The finalizer builds a similar `LeakCheckParams`, optionally expands `--xtree-leak-file`, forces full leak checking and all reachedness categories for xtree leak output, runs detection with a bogus thread id, and frees the expanded filename.

Allocation validation uses a nested switch on `struct AlignedAllocInfo::alloc_kind`. Allocation requests check power-of-two and zero-size rules. Sized delete/free variants look up the allocation in `MC_(malloc_list)` and compare `mc->szB`; aligned delete/free variants compare `orig_alignment` with `mc->alignB`. The default arm asserts false.

Origin loads are hierarchical. Aligned small loads consult a single origin-cache line descriptor; misaligned larger loads split into smaller loads and merge their origins. Larger loads (`16`, `32`) combine `8`-byte chunks. Origin stores mirror this hierarchy: aligned stores directly update descriptor nibbles and origin words; misaligned stores split recursively into smaller stores. Bulk set/clear routines first advance to 32-byte alignment with 1/2/4/8/16-byte stores, process a fast 32-byte loop, then handle the tail.

Initialization is two-phase. `mc_pre_clo_init` registers Memcheck metadata, callbacks, memory trackers, malloc replacements, shadow-memory structures, hash tables, and startup checks before command-line options are known. `mc_post_clo_init` then chooses origin-aware or non-origin stack/brk trackers based on `MC_(clo_mc_level)`, initializes the large origin cache only for level 3, allocates the `MC_Chunk` pool allocator, and enables full xtree memory profiling if requested.

## State And Data Effects

- Shadow memory state is modified through earlier helpers called here: `MC_(make_mem_noaccess)`, `make_mem_undefined_w_tid_and_okind`, `MC_(make_mem_defined)`, `make_mem_defined_if_addressable`, `MC_(copy_address_range_state)`, and stack/brk/mmap/mprotect tracking callbacks.
- Client-described blocks use global `cgbs`, `cgb_used`, and `cgb_discards`. Creation allocates a slot, copies the user description with `VG_(strdup)`, and records an `ExeContext`; discard zeroes the slot and frees the description.
- Leak count requests write through caller-provided `UWord**` pointers using global leak totals such as `MC_(bytes_leaked)`, `MC_(bytes_indirect)`, `MC_(blocks_reachable)`, and `MC_(bytes_suppressed)`.
- Custom allocation requests mutate `MC_(malloc_list)` through allocation/free handlers and mark redzones noaccess when supplied.
- Mempool requests mutate `MC_(mempool_list)` through `MC_(create_mempool)`, `destroy`, `alloc`, `free`, `trim`, `move`, `change`, and `exists`.
- Address-error ignore ranges are changed through `modify_ignore_ranges`; finalization scans `gIgnoredAddressRanges` and warns for remaining `IAR_ClientReq` ranges.
- Origin state is stored in `OCacheLine` entries. Each 32-bit word has a 4-bit `descr` mask that says which bytes carry an origin, and a single `w32` origin tag shared by those bytes. Store helpers may clear descriptor bits for defined bytes, extend an existing origin when possible, or overwrite prior per-word origin information when multiple origins cannot be represented.
- `mc_post_clo_init` initializes `ocacheL1` and all `ocachesL2` buckets only when origin tracking is active; otherwise it asserts they remain null.
- Statistics output reads global counters for freelist size, sanity checks, auxiliary maps, SecMap counts, secondary vbit nodes, shadow memory size estimates, origin cache behavior, and NIA-to-ECU cache behavior.

## Dependencies

- Client request IDs come from `memcheck.h` and Valgrind core request definitions. Internal allocation validation depends on `AlignedAllocKind` and `struct AlignedAllocInfo` from `pub_tool_replacemalloc.h`, populated by replacement malloc/free/delete wrappers.
- Leak checking depends on `LeakCheckParams`, leak modes, reachedness bitsets, heuristic option globals, `MC_(detect_memory_leaks)`, and leak total globals maintained by `mc_leakcheck.c` and earlier Memcheck code.
- Allocation and mempool handling depend on APIs defined outside this chunk: `MC_(new_block)`, `MC_(handle_resizeInPlace)`, `MC_(handle_free)`, `MC_(create_mempool)`, and related mempool functions.
- Error reporting depends on `MC_(record_user_error)`, `MC_(record_overlap_error)`, `MC_(record_bad_alignment)`, `MC_(record_unsafe_zero_size)`, `MC_(record_size_mismatch_error)`, `MC_(record_align_mismatch_error)`, and tool error callbacks registered in `mc_pre_clo_init`.
- Origin helpers depend on origin-cache internals defined earlier in this file: `OCacheLine`, `find_OCacheLine`, `oc_line_offset`, `OC_W32S_PER_LINE`, `OC_PRECISION_STORE`, and assertion/stat counters.
- Tool registration depends on Valgrind core `VG_(needs_*)`, `VG_(track_*)`, `VG_(basic_tool_funcs)`, malloc replacement hooks, XML/stats/watchpoint APIs, and the final `VG_DETERMINE_INTERFACE_VERSION` macro.
- Platform behavior is conditional on `PERF_FAST_STACK`, `MC_PROFILE_MEMORY`, `VGO_solaris`, and `VG_WORDSIZE`.

## Risks And Invariants

- The chunk starts mid-monitor-command case. The switch selector, command parsing, and earlier monitor cases are outside the range, so the visible `vbits` output code cannot be fully interpreted in isolation.
- `mc_handle_client_request` relies on ABI-stable argument positions. Many cases cast raw `UWord` arguments to pointers or sizes without local validation beyond request-specific checks.
- `VG_USERREQ__COUNT_LEAKS` and `VG_USERREQ__COUNT_LEAK_BLOCKS` write through client pointers but rely on the public macros having pre-initialized those outputs to make them defined; the local comments explicitly call this out as an unresolved rough edge.
- The malloc-like redzone path marks `p - rzB` and `p + sizeB` noaccess without local overflow/underflow checks. Correctness depends on caller contract and lower-level shadow-memory range handling.
- Alignment validation intentionally encodes platform and API-specific rules. The comments note Illumos behavior and size-zero differences; changes here risk false positives or missed diagnostics for replacement allocator wrappers.
- The origin cache stores only one origin tag per 32-bit word. `OC_PRECISION_STORE` preserves information when the incoming origin matches the existing one, but conflicting origins force loss of previous origin detail.
- Misaligned origin loads/stores recursively split at fixed offsets. For example a misaligned 4-byte operation stores two 2-byte halves at `a` and `a + 2`; correctness depends on the smaller helpers handling any remaining crossing/alignment cases.
- `mc_print_stats` has an apparent invariant-check typo in the non-origin branch: the loop asserts `ocachesL2[1] == NULL` instead of indexing `i`. This still catches a non-null bucket 1 but would not directly assert other buckets in that loop.
- `mc_mark_unaddressable_for_watchpoint` does not preserve prior addressability or definedness. Its comment states it assumes watched memory was addressable and defined before insertion.
- Startup assertions hard-code assumptions about `sizeof(UWord)`, `sizeof(Addr)`, `MAX_PRIMARY_ADDRESS`, and `MASK()` values for 32-bit vs 64-bit builds; these are critical invariants for shadow-memory fast paths.

## Unresolved Cross-Chunk References

- The beginning of `handle_gdb_monitor_command`, including command tokenization and cases before `vbits`/`xtmemory`, is before line 6945.
- `mc_get_or_set_vbits_for_client`, `gdb_xb`, `is_mem_addressable`, `is_mem_defined_comprehensive`, and most memory-state mutation helpers are defined earlier in this same source file.
- Client block globals and `alloc_client_block()` are defined immediately before this chunk, but their broader reporting and address-description use require earlier/later code.
- Origin-cache layout, initialization, eviction, and `find_OCacheLine` behavior are defined before this chunk; this chunk only exposes the public helper operations over that cache.
- `MC_(instrument)` and `MC_(final_tidy)` are registered here but implemented outside this range, mainly in translation/instrumentation code.
- Leak checker implementation and final leak result accounting are outside this chunk, so the exact meaning of `bytes_dubious`, `bytes_indirect`, reachedness masks, and xtree leak output is only visible by following `MC_(detect_memory_leaks)`.
- Replacement allocator wrappers that construct `AlignedAllocInfo` and issue `_VG_USERREQ__MEMCHECK_VERIFY_ALIGNMENT` are outside this file range.
- The Valgrind core callback contracts for `VG_(track_*)`, `VG_(needs_*)`, and malloc replacement registration are external to Memcheck and not defined in this chunk.

