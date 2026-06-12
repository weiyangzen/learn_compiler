# Research: sources/newlib-cygwin/libgloss/bfin/include/cplbtab.h

## Purpose

`cplbtab.h` declares the shared CPLB table shape, global CPLB-control state, and public C entry points for Blackfin CPLB/cache initialization and maintenance. It is the interface between table-providing startup code, CPLB replacement/fault handlers, and cache-management routines.

## Important APIs and Data Structures

The central data structure is:

```c
typedef struct {
  unsigned long addr;
  unsigned long flags;
} cplb_entry;
```

The file also declares these globals:

- `dcplbs_table[]` for data CPLB entries.
- `icplbs_table[]` for instruction CPLB entries.
- `__cplb_ctrl` for cache/CPLB control flags, using values from `cplb.h`.

Declared functions are:

- `cplb_init(int _enable_cpls_caches)` to initialize CPLB/cache state.
- `cplb_mgr(int _is_data_miss, int _enable_cache)` to handle CPLB replacement or miss management.
- `cplb_hdr(void)` as the CPLB fault/header entry point.
- `cache_invalidate(int _caches)`, `icache_invalidate(void)`, `dcache_invalidate(int _caches)`, and `dcache_invalidate_both(void)` for cache invalidation.
- `flush_data_cache(void)`, `flush_data_buffer(void *_start, void *_end, int _invalidate)`, `disable_data_cache(void)`, and `enable_data_cache(int _cplb_ctrl)` for data-cache flushing and enable/disable transitions.

The declarations are wrapped in `extern "C"` for C++ consumers.

## Control Flow

The header itself has no executable control flow. Preprocessor flow applies `#pragma once`, conditionally marks the file as a system header when `__NO_BUILTIN` is not defined, enters the `_CPLBTAB_H` include guard, includes `cplb.h`, optionally suppresses MISRA rules for basic types and incomplete array declarations, declares the struct, globals, and functions, then restores diagnostics.

## Dependencies

`cplbtab.h` depends on `cplb.h` for CPLB control masks, policy flags, invalidate selectors, and table-size conventions. The declared arrays and functions must be defined elsewhere in the Blackfin libgloss/runtime sources or by board-specific startup objects. The function prototypes assume C ABI linkage and Blackfin runtime semantics for CPLB faults, cache invalidation, and data-buffer flushing.

## Integration Points

This header is included by application startup, linker-script-associated table providers, exception handlers, and cache-control code. `dcplbs_table` and `icplbs_table` integrate memory-map policy with `cplb_init` and `cplb_mgr`. The cache functions provide user-facing or runtime-facing hooks for invalidating instruction/data caches, flushing dirty data, and changing data-cache enablement around DMA or memory-protection transitions.

## Risks

The table arrays are declared with unspecified length, so mismatched definitions can exceed or undersupply the 16-entry convention from `cplb.h` without this header detecting it. The `cplb_init` parameter name appears as `_enable_cpls_caches`, likely a spelling variant of CPLB/cache enable flags; callers must still pass the `cplb.h` control mask values. `flush_data_buffer` accepts raw pointers and an invalidate flag with no static validation of alignment, ordering, or cache-line coverage. In C++ builds, definitions must match the `extern "C"` ABI or linking will fail.

## Test and Build Signals

Build signals include successful C and C++ compilation of consumers, link-time resolution of `dcplbs_table`, `icplbs_table`, `__cplb_ctrl`, and every declared routine, and no duplicate/conflicting table definitions. Runtime signals should cover CPLB initialization with both cache-enabled and cache-disabled modes, instruction and data CPLB miss handling through `cplb_mgr`/`cplb_hdr`, data-cache disable/enable transitions, full cache flushes, and range-based `flush_data_buffer` behavior around DMA-visible memory.
