# Research: sources/sparse/allocate.c

## Purpose
This file implements sparse's blob allocator for parser/compiler objects that are allocated frequently and usually freed in bulk.

## Important APIs/data structures
It implements `protect_allocations`, `drop_all_allocations`, `free_one_entry`, `allocate`, `show_allocations`, and `get_allocator_stats`. It instantiates allocators for identifiers, tokens, contexts, symbols, operands, expressions, statements, strings, scopes, IR objects, and raw bytes using macros from `allocate.h`.

## Control flow
`allocate` first reuses a freelist entry when available, otherwise aligns the requested size, allocates a new `allocation_blob` through `blob_alloc` when the current blob lacks room, and returns a slice of the blob. `drop_all_allocations` walks blobs and releases them with `blob_free`.

## Dependencies
It depends on `allocate.h`, `compat.h` for `blob_alloc`/`blob_free`, `lib.h` for `die`, and type definitions from tokenizer, symbol, scope, expression, and linearization headers.

## Integration points
Most sparse front-end and IR objects use these typed allocators through generated `__alloc_*`, `__free_*`, `clear_*_alloc`, and stats functions.

## Risks
The freelist is safe only for fixed-size, sufficiently aligned allocations. Bulk dropping invalidates all allocated objects. `show_allocations` divides by totals/allocations, so empty allocator stats should be handled carefully by callers.

## Test/build signals
Build success confirms all allocator instantiations see complete type definitions. Runtime signals include parser stability, memory stats output, and validation tests avoiding allocator corruption.
