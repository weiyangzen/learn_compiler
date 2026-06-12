# Research: sources/valgrind/include/pub_tool_oset.h

## Purpose

`pub_tool_oset.h` declares Valgrind's ordered-set container, supporting duplicate-free word sets and generic element sets with ordered iteration and optional pool-backed allocation.

## Important APIs and Data Structures

`OSet` is opaque. `OSetCmp_t` compares a key pointer against an element pointer. Word-set APIs include `VG_(OSetWord_Create)`, `VG_(OSetWord_Destroy)`, `VG_(OSetWord_Size)`, `VG_(OSetWord_Insert)`, `VG_(OSetWord_Contains)`, `VG_(OSetWord_Remove)`, `VG_(OSetWord_ResetIter)`, and `VG_(OSetWord_Next)`. Generic APIs include `VG_(OSetGen_Create)`, `VG_(OSetGen_Create_With_Pool)`, `VG_(OSetGen_Destroy)`, `VG_(OSetGen_AllocNode)`, `VG_(OSetGen_FreeNode)`, `VG_(OSetGen_EmptyClone)`, `VG_(OSetGen_Size)`, `VG_(OSetGen_Insert)`, `VG_(OSetGen_Contains)`, `VG_(OSetGen_Lookup)`, `VG_(OSetGen_LookupWithCmp)`, `VG_(OSetGen_Remove)`, `VG_(OSetGen_ResetIter)`, `VG_(OSetGen_ResetIterAt)`, and `VG_(OSetGen_Next)`.

## Control Flow

Callers create an OSet with allocator callbacks, allocate generic nodes through `OSetGen_AllocNode`, insert them, perform lookups/removals by key address, and iterate in sorted order after resetting the iterator. Insertions and removals clear iterators so traversal must be restarted.

## Dependencies

It includes `pub_tool_basics.h` for word types and allocator callback types. Pool-backed generic OSets integrate with `pub_tool_poolalloc.h` semantics, though this header only references the concept in comments.

## Integration Points

OSets are reusable ordered indexes for address ranges, metadata records, debug information, and tool analyses that need deterministic ordered traversal. Shared pools through `OSetGen_EmptyClone` can reduce memory overhead for similar sets.

## Risks

Duplicates assert. Generic nodes must be allocated and freed through the OSet APIs, not directly through `VG_(malloc)`/`VG_(free)`. Mutating fields used by the comparator after insertion corrupts ordering. Fast comparison requires `cmp == NULL` and `keyOff == 0` and is unsuitable for signed ordering assumptions.

## Test and Build Signals

Signals include insertion/removal ordering tests, duplicate assertion tests, iterator reset/clear behavior, `ResetIterAt` boundary tests, generic key-offset comparisons, pool-backed allocation reuse, and shared pool reference cleanup.
