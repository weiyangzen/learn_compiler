# Research: sources/valgrind/cachegrind/cg_sim.c

## Purpose
`cg_sim.c` implements Cachegrind's write-allocate cache simulator for instruction, data, and last-level caches. It is included directly by `cg_main.c`.

## Important APIs/Data Structures
- `cache_t2` expands `cache_t` with derived set counts, masks, line-size bits, tag shift, display text, and tag storage.
- Static caches `I1`, `D1`, and `LL` hold simulator state.
- `cachesim_initcache()` allocates and initializes tag arrays.
- `cachesim_setref_is_miss()` applies LRU-like MRU promotion within a set.
- `cachesim_ref_is_miss()` handles references within one line or straddling exactly two adjacent lines.
- `cachesim_I1_doref_Gen()`, `cachesim_I1_doref_NoX()`, and `cachesim_D1_doref()` update L1 and LL miss counters.

## Control Flow
Post-initialization calls `cachesim_initcaches()` with validated cache configs. Runtime instrumentation calls the I1 or D1 reference helpers. Each helper checks the first-level cache; on miss it increments first-level misses and then checks the LL cache. The special `IrNoX` path avoids a generic straddle check when instrumentation-time analysis proves an instruction read stays in one equal-sized I1/LL line.

## Dependencies
It depends on `cache_t` from `cg_arch.h`, Valgrind allocation/formatting/assertion helpers, and power-of-two cache properties guaranteed by `cg_arch.c`.

## Integration Points
`cg_main.c` uses `cachesim_is_IrNoX()` while building events and calls the cache reference helpers from logging functions. The `desc_line` fields are emitted into Cachegrind output headers.

## Risks
- References straddling more than two cache lines trigger `tool_panic`; callers cap large data sizes to avoid this.
- The simulator counts a two-line straddling access as one access and at most one miss by design.
- Tags are initialized to zero, so an early reference to block zero can appear warm unless surrounding address behavior prevents it.
- The replacement model is simple MRU/LRU ordering, not a hardware-exact cache model.

## Test/Build Signals
Signals include successful initialization for validated cache configs, stable miss counts on microbenchmarks with known locality, correct handling of one-line and two-line references, and absence of multi-line straddle panics in normal Cachegrind runs.
