# Research: sources/valgrind/memcheck/mc_include.h

## Purpose
`mc_include.h` is the private umbrella header for Memcheck internals. It defines shared data structures, constants, option declarations, and cross-module function prototypes used by Memcheck source files.

## Important APIs and Data Structures
- `MC_(str)` prefixes Memcheck-private symbols with `vgMemCheck_`.
- Heap tracking defines `MC_AllocKind`, `MC_Chunk`, `MC_Mempool`, redzone size state, malloc/mempool hash tables, and allocation/free/mempool wrapper APIs.
- Shadow memory declarations expose addressability/definedness operations such as `MC_(make_mem_noaccess)`, `MC_(make_mem_defined)`, and `MC_(copy_address_range_state)`.
- Origin tracking constants `MC_OKIND_UNKNOWN`, `MC_OKIND_HEAP`, `MC_OKIND_STACK`, and `MC_OKIND_USER` define the low-bit kind field in origin tags.
- Optional memory profiling declares `MCPE_*` event counters and `PROF_EVENT`.
- V/A bit constants define shadow values for defined and undefined bytes/words and secondary-map size assumptions.
- Leak checking defines `Reachedness`, reachability masks, leak counters, `LeakCheckMode`, `LeakCheckDeltaMode`, `LossRecordKey`, `LossRecord`, and `LeakCheckParams`.
- Error and suppression declarations expose Memcheck's core callback API and error recording functions.
- Command-line option externs define Memcheck behavior such as partial loads, freed-block queues, leak checks, leak heuristics, malloc/free fill, stacktrace retention, `mc_level`, mismatch display, realloc-zero display, expensive definedness checks, and ignored stack ranges.
- Instrumentation helper prototypes declare V-bit load/store helpers, origin load/store helpers, stack-uninit helpers, `MC_(instrument)`, `MC_(final_tidy)`, and startup checks.

## Control Flow
- This header does not execute logic; it establishes contracts between Memcheck modules.
- Allocation wrappers update `MC_Chunk` and `MC_Mempool` state, which error reporting later consumes.
- Instrumentation emits calls to helper functions declared here, which then record errors through the error APIs also declared here.
- Leak checking produces `LossRecord` objects and passes them to `MC_(record_leak_error)`/printing paths.

## Dependencies
- Requires Valgrind core types such as `SizeT`, `Addr`, `ThreadId`, `ExeContext`, `VgHashTable`, `PoolAlloc`, `IRSB`, `IRType`, `IRRegArray`, `V128`, `V256`, `Supp`, `Error`, `AddrInfo`, and `VgRes`.
- The including C files must include the relevant public Valgrind headers before this private header, as seen in `mc_errors.c`.

## Integration Points
- Shared by `mc_main.c`, `mc_malloc_wrappers.c`, `mc_leakcheck.c`, `mc_translate.c`, `mc_machine.c`, and `mc_errors.c`.
- Bridges generated instrumentation, shadow memory, heap metadata, leak detection, and core Valgrind error/suppression callbacks.
- Public client-facing behavior is still exposed through `memcheck.h`; this file is internal and listed as `noinst_HEADERS`.

## Risks
- Bitfield layout in `MC_Chunk` reserves two bits for allocation kind; size assumptions must remain valid on supported word sizes.
- `SM_SIZE` and `SM_MASK` are marked "do not change" because many shadow-memory assumptions depend on 64 KB secondary maps.
- Adding profiling events must keep `MCPE_LAST` last and maintain array bounds.
- Enum values and masks for `Reachedness` and leak heuristics are used in command-line parsing and suppressions; reordering can alter output compatibility.
- Prototype drift between this header and implementation files will break the Memcheck build quickly.

## Test/Build Signals
- Successful Memcheck compilation is the primary signal that private contracts are synchronized.
- Regression tests should exercise allocation tracking, mempools, shadow memory, origin tracking, leak reports, suppression matching, and instrumentation helper calls.
