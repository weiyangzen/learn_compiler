# Research: sources/mold/third-party/mimalloc/src/prim/osx/alloc-override-zone.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/osx/alloc-override-zone.c`
Purpose: macOS allocator override via the malloc zone API, optionally reinforced by DYLD interposition to route Apple-specific allocation entry points into mimalloc.

- This file is only active with `MI_MALLOC_OVERRIDE` on Apple platforms.
- `mi_malloc_zone` and `mi_introspect` define a custom `malloc_zone_t` plus introspection callbacks; most zone entry points simply forward to `mi_malloc`, `mi_calloc`, `mi_realloc`, `mi_malloc_aligned`, `mi_cfree`, `mi_good_size`, `mi_stats_print`, and `mi_collect`.
- `zone_size` defensively returns 0 for pointers outside mimalloc heap regions, preventing accidental claims over foreign allocations.
- Two strategies exist: with `MI_OSX_INTERPOSE` and `MI_SHARED_LIB_EXPORT`, a large interpose table overrides `malloc_*` and `malloc_zone_*` symbols directly; otherwise a constructor registers the mimalloc zone and reorders/unregisters default and purgeable zones.
- `mi_get_default_zone` differs by mode: the interpose path lazily ensures registration of `mi_malloc_zone`, while the non-interpose path queries the current zone list.
- Several APIs are intentionally stubbed or conservative (`zone_destroy`, lock/log routines, statistics fields), indicating compatibility priority over perfect zone emulation.
- Integration role: this is platform-specific glue for making mimalloc the process allocator on macOS in a way compatible with Apple’s zone-based allocator API.
- Dependencies include core mimalloc allocation/stat APIs, `_mi_os_page_size`, `mi_is_in_heap_region`, and many macOS malloc-zone symbols.
- Risk: comments explicitly note robustness issues if allocations occurred before zone takeover; interposition is presented as safer than pure zone registration.
- Risk: introspection/statistics are incomplete, so tooling expecting full libmalloc semantics may see degraded diagnostics.
- Study note: this file is about process integration, not allocation mechanics; pair it with `prim/osx/prim.c` and generic init hooks.
