# Research: sources/valgrind/cachegrind/cg_arch.h

## Purpose
`cg_arch.h` declares the cache configuration data model and public-internal functions used by Cachegrind's main tool code to parse and finalize cache simulator settings.

## Important APIs/Data Structures
- `cache_t` stores cache `size`, `assoc`, and `line_size` in bytes.
- `MIN_LINE_SIZE` is 16, preventing instruction references from straddling too many cache lines for the simulator.
- `UNDEFINED_CACHE` is `{ -1, -1, -1 }` for static command-line cache placeholders.
- `VG_(str_clo_cache_opt)()` detects and parses cache-related command-line options.
- `VG_(post_clo_init_configure_caches)()` finalizes auto-detected/default/user cache settings.
- `VG_(print_cache_clo_opts)()` prints usage text for cache options.

## Control Flow
This header has no runtime control flow, but it defines the call sequence used by `cg_main.c`: initialize `clo_*` caches to `UNDEFINED_CACHE`, pass command-line arguments through `VG_(str_clo_cache_opt)()`, then finalize concrete `I1`, `D1`, and `LL` cache structs after all options are known.

## Dependencies
It assumes Valgrind tool basic types such as `Int`, `Bool`, and `HChar` have already been made available by including translation units.

## Integration Points
The header is included by `cg_arch.c` and `cg_main.c`. The `cache_t` shape is also consumed by the cache simulator included from `cg_sim.c`.

## Risks
- `UNDEFINED_CACHE` semantics rely on all fields being `-1`; partial definitions are considered defined by the implementation macro.
- Changing `cache_t` requires coordinated changes in parser, simulator initialization, and output formatting.
- Lowering `MIN_LINE_SIZE` can violate assumptions in `cg_sim.c`.

## Test/Build Signals
Signals are successful Cachegrind compilation across architectures, correct help text including cache options, and startup validation of manual cache settings.
