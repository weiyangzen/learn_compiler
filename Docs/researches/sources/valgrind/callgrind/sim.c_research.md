# Research: sources/valgrind/callgrind/sim.c

## Purpose
`sim.c` implements Callgrind's cache simulator and cache-related event-set interface. It models instruction, data, and last-level caches; optional write-back, hardware prefetch, and cache-use metrics; helper functions called from instrumented code; command-line parsing for simulator options; dump descriptions; and cache statistics printed at program exit.

## Important APIs/Data Structures
- `cache_t2` stores resolved cache configuration, tag arrays, masks, line-use metadata, and description strings for `I1`, `D1`, and `LL`.
- `line_use` and `line_loaded` record cache-line access counts, byte-use masks, attribution cost base, and dependency on higher-level cache use.
- `CacheResult` distinguishes `Hit`, `Miss`, and `MissDirty`; `CacheModelResult` distinguishes `L1_Hit`, `LL_Hit`, `MemAccess`, and `WriteBackMemAccess`.
- `simulator` holds active function pointers for `I1_Read`, `D1_Read`, and `D1_Write`, selected by `cachesim_post_clo_init()`.
- Core reference paths include `cachesim_ref()`, `cachesim_ref_wb()`, `prefetch_*()`, `cacheuse_*_doRead()`, and `cacheuse_LL_access()`.
- Instrumentation helpers include `log_1I0D()`, `log_2I0D()`, `log_3I0D()`, `log_1I1Dr()`, `log_0I1Dr()`, `log_1I1Dw()`, and `log_0I1Dw()`.
- Public integration is the `struct cachesim_if CLG_(cachesim)` instance with option, initialization, clear, dump, stat, instruction-cost, and finish hooks.

## Control Flow
After command-line parsing, `cachesim_post_clo_init()` either disables all cache helper pointers when cache simulation is off or asks Valgrind to configure I1, D1, and LL cache parameters. It computes `CLG_(min_line_size)`, rejects cache configurations whose line size is smaller than the largest guest register access, initializes the three cache structures, installs helper function addresses into `CLG_(cachesim)`, and selects the active simulator function pointers according to `--cacheuse`, `--simulate-hwpref`, and `--simulate-wb`.

During instrumented execution, helpers receive `InstrInfo` plus optional data address/size arguments. They set `current_ii`, run the selected simulator function for instruction and/or data access, and, if collection is active, call `inc_costs()` to update both per-instruction or skipped costs and the current thread's aggregate cost array. Multi-instruction helpers merge adjacent instruction reads to reduce helper-call overhead.

The simple model uses MRU replacement within each set and treats a two-line-straddling access as one logical miss if either line misses. The write-back model stores dirty state in low tag bits and returns `WriteBackMemAccess` when a miss evicts a dirty LL line. The prefetch model detects sequential LL block streams per page bucket and speculatively touches a future or previous LL line. Cache-use mode tracks per-line byte masks and use counts, attributes spatial/access loss back to the instruction that loaded the line, and flushes remaining line-use accounting in `cacheuse_finish()`.

## Dependencies
The file includes `global.h` and `cg_arch.c`, and it depends on Valgrind cache auto-detection/configuration helpers, Valgrind allocation and message APIs, and Callgrind event-set/cost helpers. It uses `CLG_(bb_base)`, `CLG_(cost_base)`, `CLG_(current_state)`, `CLG_(sets)`, `CLG_(total_cost)`, and event-group offsets shared with `main.c` and the dump/cost code.

## Integration Points
- `main.c` emits helper calls through function pointers and names stored in `CLG_(cachesim)`.
- `CLG_(init_eventsets)()` registers event groups whose layout must match what the helpers update: instruction refs/misses, data read/write refs/misses, optional dirty misses, cache-use metrics, branch events, bus events, allocation, and syscall time.
- `cachesim_parse_opt()` is called from Callgrind command-line option processing for cache options and `--cacheuse`.
- `cachesim_add_icost()` is called at dump time to roll per-instruction BBCC costs into output costs.
- `cachesim_dump_desc()` and `cachesim_printstat()` feed profile descriptions and end-of-run user summaries.

## Risks
The simulator assumes cache sizes and line sizes are powers compatible with mask-based set selection. Accesses that straddle more than two cache lines panic, so `CLG_(min_line_size)` and instrumentation-side truncation for large dirty helpers are important. Cache-use mode reuses lower tag bits as line-use indexes and is incompatible with some associativity/tag-shift combinations. `--cacheuse` disables write-back and hardware-prefetch modes with warnings, so option interactions can surprise tests. Helper prototypes and event-set offsets must remain synchronized with `main.c`; a mismatch corrupts costs. Write-back dirty flags depend on `CACHELINE_FLAGMASK` being free in tag values.

## Test/Build Signals
Build signals include successful compilation with `cg_arch.c`, Valgrind cache-option helpers, and Callgrind event-group declarations. Runtime validation should exercise default cache simulation, `--simulate-wb=yes`, `--simulate-hwpref=yes`, `--cacheuse=yes`, cache options with non-default sizes, and cache simulation disabled. Expected signals are stable `I1`, `D1`, `LL`, dirty-miss, prefetch, and cache-use counters, no "item straddles more than two cache sets" panics, correct profile `desc:` cache lines, and passing Callgrind simulator tests such as `simwork*` and `notpower2*`.
