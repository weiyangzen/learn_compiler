# Research: sources/sparse/ptrmap.c

## Purpose
`ptrmap.c` implements a compact pointer-key to pointer-value map as a linked list of small fixed-size blocks.

## Important APIs/Data Structures
- Internal `struct ptrpair` stores one `void *key` and `void *val`.
- Internal `struct ptrmap` stores `next`, count `nr`, and seven pairs (`MAP_NR`).
- Public implementation functions are `__ptrmap_add()`, `__ptrmap_lookup()`, and `__ptrmap_update()`.

## Control Flow
Add uses the head and its immediate next block as a fast insertion area; if no block has capacity, it allocates a new block and links it after the head. Lookup scans all blocks and all populated pairs linearly. Update scans for an existing key, mutates the value if found, or appends a new pair if absent.

## Dependencies
Includes `ptrmap.h` and `allocate.h`, plus `<stddef.h>`. Allocation is supplied by `DECLARE_ALLOCATOR(ptrmap)` and `ALLOCATOR(ptrmap, "ptrmap")`.

## Integration Points
- `ptrmap.h` wraps these untyped functions with typed map accessors via `DECLARE_PTRMAP`.
- Suitable for small maps where pointer identity, not object equality, is the key relation.

## Risks
- Lookup/update are O(n) linear scans; this is not a scalable hash map.
- Duplicate keys can be introduced by calling `__ptrmap_add()` directly rather than update.
- `NULL` values are indistinguishable from missing entries in the lookup API.
- The typed wrapper casts through incompatible struct types, relying on compatible initial layout.

## Test/Build Signals
- Tests should cover empty lookup, add, update existing key, update missing key, multiple block growth, duplicate-key behavior, and `NULL` value semantics.
