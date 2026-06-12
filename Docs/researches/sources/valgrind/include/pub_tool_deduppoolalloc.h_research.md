# Research: sources/valgrind/include/pub_tool_deduppoolalloc.h

## Purpose

`pub_tool_deduppoolalloc.h` declares a pool allocator that stores only one copy of byte-identical elements. It is a memory-saving dictionary for immutable elements and strings where duplicate values are common.

## Important APIs and Data Structures

`DedupPoolAlloc` is opaque. `VG_(newDedupPA)` creates a pool using caller-provided allocation and free functions. `VG_(allocEltDedupPA)` returns a stable address for a unique variable-size element. `VG_(allocFixedEltDedupPA)` returns a compact 1-based element number for fixed-size elements. `VG_(indexEltNumber)` maps such a number back to an address. `VG_(allocStrDedupPA)` interns strings and reports whether the string is new. `VG_(freezeDedupPA)` releases deduplication metadata, `VG_(sizeDedupPA)` reports unique element count, and `VG_(deleteDedupPA)` frees the allocator.

## Control Flow

A caller creates a `DedupPoolAlloc`, chooses exactly one allocation mode for that pool, inserts immutable elements, optionally indexes numbered elements, and finally freezes or deletes the pool. After `freezeDedupPA`, no further insertion is valid.

## Dependencies

It includes `pub_tool_basics.h` for `UWord`, `SizeT`, `Bool`, `Alloc_Fn_t`, and `Free_Fn_t`. It usually composes with `pub_tool_mallocfree.h` allocators.

## Integration Points

This allocator is suitable for debug-info tables, metadata dictionaries, and other tool data structures that benefit from string or fixed-record interning. It complements `pub_tool_poolalloc.h` but adds equality lookup before allocation.

## Risks

Elements must not be modified after insertion, and structs must have initialized padding because equality compares all bytes. Address stability differs by API: `allocEltDedupPA` addresses stay stable, while numbered fixed/string element addresses can change until the pool is frozen. Mixing allocation modes in one pool is invalid.

## Test and Build Signals

Useful tests insert duplicate and distinct elements, verify numbering starts at 1, verify `newStr`, check address stability rules before and after freeze, and run allocator cleanup under heap profiling or leak checks. Build signals are allocator callback type compatibility and absence of NULL returns.
