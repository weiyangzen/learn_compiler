# Research: sources/valgrind/coregrind/m_deduppoolalloc.c

## Purpose

`m_deduppoolalloc.c` implements a pool allocator that stores only one copy of equal elements. It is used when many allocations may repeat identical byte sequences or strings, reducing memory consumption by combining a growable pool store with a hash table lookup layer.

## Important APIs/Data Structures

- `struct _DedupPoolAlloc` owns allocator configuration, pool tracking, dedup hash state, current-pool cursors, and allocation statistics.
- `ht_node` is the hash-table node type. Its `key` is the SDBM hash, `elt` points at the stored element, and `eltSzBorStrNr` is either the byte size for normal elements or the assigned unique string number for string pools.
- `VG_(newDedupPA)(poolSzB, eltAlign, alloc_fn, cc, free_fn)` creates a dedup pool allocator with an `XArray` of pools, a hash table, and a `PoolAlloc` for hash nodes.
- `VG_(deleteDedupPA)(ddpa)` freezes if needed, frees all pools, deletes the pool list, and frees the allocator object.
- `VG_(freezeDedupPA)(ddpa, shrink_block)` destroys insertion-only structures and optionally shrinks the last pool, leaving stored data but disabling further dedup insertion.
- `VG_(allocEltDedupPA)(ddpa, eltSzB, elt)` returns the canonical stored copy for an arbitrary element.
- `VG_(allocStrDedupPA)(ddpa, str, newStr)` switches the allocator into string mode on first use, returns a stable 1-based string number, and tells the caller whether the string was newly inserted.
- `VG_(allocFixedEltDedupPA)(ddpa, eltSzB, elt)`, `VG_(indexEltNumber)(ddpa, eltNr)`, and `VG_(sizeDedupPA)(ddpa)` implement fixed-size element numbering and reverse lookup.

## Control Flow

Construction initializes alignment, callbacks, bookkeeping arrays, a hashtable for element lookup, and a separate pool allocator for `ht_node` objects. On allocation, `allocEltDedupPA` increments `nr_alloc_calls`, hashes the input bytes with `sdbm_hash`, and probes the hash table with either byte comparison (`cmp_pool_elt`) or string comparison (`cmp_pool_str`). Existing matches return the previously stored element.

For a new element, allocation either creates a dedicated pool for elements too large for the configured pool size, allocates a fresh pool, grows the fixed-size pool, or consumes space from the current pool. The bytes are copied into aligned pool storage, an `ht_node` is allocated from `ht_node_pa`, metadata is filled, and the node is inserted into the hash table.

Fixed-size mode uses exactly one pool so element numbers can be computed by offset. When that pool fills, `ddpa_add_new_pool_or_grow` doubles its size, copies existing element bytes, updates every hash node's `elt` pointer by the relocation offset, replaces the old pool in the `XArray`, and continues. String mode assigns unique numbers based on the hash-table node count before insertion.

Freezing optionally prints statistics, verifies fixed-size mode has one pool, shrinks the current pool if requested and useful, destroys the hash table using a dummy free function because nodes belong to `ht_node_pa`, deletes `ht_node_pa`, and sets both insertion structures to `NULL`.

## Dependencies

The file depends on core Valgrind basics, libc-style memory/string helpers, assertions, `XArray`, `VgHashTable`, `PoolAlloc`, options, malloc/free callback types, and debug logging. It uses `VG_(memset)`, `VG_(memcpy)`, `VG_(memcmp)`, `VG_(strcmp)`, `VG_(strlen)`, `VG_ROUNDUP`, `VG_(HT_*)`, `VG_(newXA)`, `VG_(addToXA)`, `VG_(dropHeadXA)`, `VG_(newPA)`, `VG_(allocEltPA)`, and `VG_(message)`.

## Integration Points

The public API is declared by `pub_core_deduppoolalloc.h` and expects callers to supply allocation/free callbacks and a cost-centre string. Statistics integrate with global options through `VG_(clo_stats)`, `VG_(clo_verbosity)`, and `VG_(debugLog_getLevel)`. `shrink_block` lets the owning allocator or arena trim the final pool after insertion is complete. Fixed-size users can store compact element numbers externally and later recover pointers via `VG_(indexEltNumber)`.

## Risks

Mode selection is one-way: normal, string, and fixed-size use cases must not be mixed after first insertion. After `VG_(freezeDedupPA)`, allocation paths assert because `ht_elements` is `NULL`. Fixed-size growth relocates the only pool, so external raw pointers to fixed elements can become stale before freeze; callers should use element numbers when relocation is possible. `sdbm_hash` takes a `UInt` length, so extremely large `SizeT` elements would truncate the hash length. String numbering relies on hash-table node count and is 1-based. Dedicated large-element pools are tracked but do not advance `curpool`, so code that assumes every stored object is in the current pool is only valid for fixed-size mode.

## Test/Build Signals

Build signals include successful compilation against `pub_core_deduppoolalloc.h` and the hashtable, XArray, and PoolAlloc APIs. Behavioral tests should verify that duplicate byte elements return the same pointer, distinct byte elements return distinct storage, strings produce stable numbers and correct `newStr` values, fixed-size allocations produce stable indexes through `VG_(indexEltNumber)`, fixed-size pool growth preserves hash lookup after relocation, and `VG_(sizeDedupPA)` reports the number of fixed elements. With stats enabled and verbosity/debug level high enough, `print_stats` should emit dedup allocation counts and hash-table stats during freeze.
