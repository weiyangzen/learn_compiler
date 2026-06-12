# Research: sources/newlib-cygwin/newlib/libc/search/hash_buf.c

## Purpose
Implements the buffer cache for Berkeley hash database pages.

## Important APIs/Data Structures
`__get_buf`, `newbuf`, `__buf_init`, `__buf_free`, `__reclaim_buf`, LRU/MRU list macros, and `BUFHEAD` flags.

## Control Flow
Initialization sets up the LRU sentinel and buffer budget. `__get_buf` searches cached pages, reuses or allocates buffers, reads disk pages when required, pins overflow chains, and updates LRU order. Free and reclaim paths write modified pages as needed and release page storage.

## Dependencies
`hash.h`, `db_local.h`, page I/O helpers `__get_page`/`__put_page`, allocation, assertions, and buffer flag conventions.

## Integration Points
Used by all hash access, overflow, and split operations to obtain bucket and overflow page memory.

## Risks
Pointer tagging and LRU manipulation are error-prone. Evicting modified or pinned pages incorrectly can corrupt the DB or lose writes. Cache-size calculations must not under-allocate below required buffers.

## Test/Build Signals
Tests should force cache hits, misses, eviction of dirty pages, overflow chain pinning, and close-time buffer reclamation with small cache sizes.
