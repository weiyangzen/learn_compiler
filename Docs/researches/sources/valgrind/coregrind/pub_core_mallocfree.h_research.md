# Research: sources/valgrind/coregrind/pub_core_mallocfree.h

## Purpose
Declares Valgrind's arena-based high-level allocator for core, tools, debuginfo, client replacement malloc, demangling, and translation-table auxiliary data.

## Important APIs/Data Structures
Defines `ArenaId`, arena constants, `VG_MIN_MALLOC_SZB`, platform `vg_mallinfo` structures, arena malloc/free/calloc/realloc/memalign/strdup, shrink, usable-size, redzone-size, mallinfo, permanent malloc, sanity/stats, and `AddrArenaInfo`.

## Control Flow
Allocator initialization provides arenas. Callers allocate through arena-specific APIs, optionally query block metadata, and shutdown/diagnostics print stats.

## Dependencies
Includes `pub_tool_mallocfree.h` and platform macros.

## Integration Points
Used by nearly all dynamic allocation in core/tools, replacement malloc reporting, debuginfo storage, demangler, and address description diagnostics.

## Risks
Arena IDs and `VG_N_ARENAS` must stay synchronized with allocator initialization. Permanent allocations must not be passed to normal arena APIs. Platform alignment constants affect ABI expectations.

## Test/Build Signals
Allocator tests should cover all arenas, redzones, memalign, shrink-in-place, mallinfo/mallinfo2, address description, leak/stats reporting, and platform alignment.
