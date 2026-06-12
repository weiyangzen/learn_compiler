# Research: sources/valgrind/include/pub_tool_wordfm.h

## Purpose

This header exposes Valgrind tool-facing finite-map and multiset containers keyed by machine words. `WordFM` is an AVL-tree-backed map from `UWord` keys to `UWord` values, with optional caller-provided key comparison. `WordBag` is a multiset of unboxed words layered over the same word-oriented storage model. The file is an interface contract only: it declares opaque types and operations while hiding allocation, tree balancing, and bag representation details in the implementation.

## Important APIs and Data Structures

- `struct _WordFM` and `struct _WordBag` are opaque handles owned through `VG_(newFM)`, `VG_(deleteFM)`, `VG_(newBag)`, and `VG_(deleteBag)`.
- `VG_(newFM)` takes an allocation function, cost-center string, deallocator, and optional `Word (*kCmp)(UWord,UWord)` comparator. A null comparator means unsigned `UWord` ordering.
- Core map operations are `VG_(addToFM)`, `VG_(delFromFM)`, `VG_(lookupFM)`, `VG_(findBoundsFM)`, `VG_(sizeFM)`, and `VG_(dopyFM)`.
- Iteration is explicit: `VG_(initIterFM)`, `VG_(initIterAtFM)`, `VG_(nextIterFM)`, and `VG_(doneIterFM)`.
- Bag operations include insertion, deletion, membership count, emptiness/singleton checks, arbitrary element retrieval, unique and total sizes, and iterator functions.

## Control Flow

Callers create a map with `VG_(newFM)`, then mutate it through add/delete calls or query it with lookup/bounds calls. Iteration has a start/next/done lifecycle, and the header warns that modifications or lookups after iterator initialization invalidate the iteration and can assert. `VG_(initIterAtFM)` starts at the smallest key greater than or equal to a caller-provided key under the map comparator. `VG_(findBoundsFM)` walks the map conceptually to bracket an absent key between lower and upper key/value pairs, falling back to caller-provided minimum and maximum sentinels for empty or edge cases. Bag usage follows the same create/mutate/query/iterate/delete lifecycle.

## Dependencies

The header includes `pub_tool_basics.h` for `Word`, `UWord`, `Bool`, `HChar`, and `SizeT`. Memory ownership is delegated to caller-supplied allocation and deallocation functions, so this interface depends on the embedding tool's allocator discipline. Comparators, finalizers, and deep-copy callbacks are also caller-provided.

## Integration Points

Tools use `WordFM` for address-keyed or word-keyed maps where ordering matters, particularly when iterating address ranges. The unsigned ordering note documents a compatibility-sensitive integration point: address-like keys must sort as `UWord`, not signed `Word`. `WordBag` integrates with counting use cases where a word can occur multiple times but callers still need unique and total cardinality. Both abstractions expose `VG_`-prefixed public tool APIs, so they are intended for Valgrind tool code rather than private core-only use.

## Risks

- Supplying a comparator inconsistent with equality can break lookup, deletion, bounds, and iteration semantics.
- `VG_(addToFM)` reports whether a key was replaced but does not return the previous value, so callers that own value resources can leak unless they handle replacement externally.
- `VG_(sizeFM)` and `VG_(sizeTotalBag)` are documented as slow because they walk storage.
- Iterator misuse is assertion-prone: modifying or even looking up in a map during an active iteration is invalid.
- `VG_(dopyFM)` callback contracts require non-null results for non-null inputs; violating this can corrupt copied maps or trigger assertions.

## Test and Build Signals

Build coverage should confirm that public users see only opaque types and that declarations compile with `pub_tool_basics.h`. Behavioral tests should exercise unsigned ordering around high-bit addresses, custom comparator ordering, duplicate replacement, deletion returning old key/value, empty and edge bracketing via `VG_(findBoundsFM)`, and iterator invalidation assertions. Bag tests should distinguish unique count from total count and verify deletion decrements counts before removing unique entries.
