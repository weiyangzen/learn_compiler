# Research: sources/valgrind/cachegrind/cg_arch.c

## Purpose
`cg_arch.c` parses, validates, auto-detects, and finalizes cache configurations for Cachegrind's cache simulator.

## Important APIs/Data Structures
- `check_cache()` validates line size, associativity, set count, power-of-two requirements, minimum line size, and size/associativity relationships.
- `parse_cache_opt()` parses `<size>,<assoc>,<line_size>` option values.
- `VG_(str_clo_cache_opt)()` handles `--I1`, `--D1`, `--L2`, and `--LL`.
- `maybe_tweak_LLc()` adjusts LL cache associativity/size when detected set counts are not powers of two.
- `configure_caches()` obtains VEX hardware cache info or falls back to architecture defaults.

## Control Flow
Command-line cache options are parsed early into `clo_*` cache structs. After command-line processing, `VG_(post_clo_init_configure_caches)()` counts user-defined caches, calls `configure_caches()`, tweaks LL cache shape if needed, validates auto-detected values, applies user overrides, and optionally prints the final cache image at verbosity 2 or higher.

## Dependencies
It depends on Valgrind tool headers for assertions, printing, option parsing, machine queries, and `VexArchInfo` cache metadata. Architecture fallback defaults are selected with `VGA_*` preprocessor macros.

## Integration Points
`cg_main.c` calls `VG_(str_clo_cache_opt)()` while processing options and `VG_(post_clo_init_configure_caches)()` during post-command-line initialization. `cg_sim.c` consumes the finalized `cache_t` values.

## Risks
- The simulator requires power-of-two line sizes and set counts; unsupported hardware shapes must be adjusted or rejected.
- LL tweaking changes associativity to preserve approximate size, which can affect miss-rate fidelity.
- Invalid auto-detected caches assert unless the user supplied an override for that cache.
- Fallback defaults may be poor approximations for modern CPUs when hardware detection is unavailable.

## Test/Build Signals
Signals include correct acceptance/rejection of `--I1`, `--D1`, and `--LL` values, verbosity output showing final cache sizes, and successful Cachegrind startup on supported architectures. Edge tests should cover non-power-of-two set counts and command-line overrides.
