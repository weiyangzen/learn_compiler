# Research: sources/valgrind/helgrind/hg_wordset.c

## Purpose

`hg_wordset.c` implements Helgrind's interned set-of-words abstraction. A `WordSetU` universe assigns a small integer `WordSet` ID to each distinct sorted vector of `UWord` values, so callers can store, compare, and reuse immutable sets cheaply. Helgrind uses these sets for locksets and lock-order graph adjacency sets, where repeated set operations are frequent and compact IDs are useful.

The implementation maintains canonical `WordVec` payloads, deduplicates equal vectors through a finite map, supports ID-to-vector lookup, and has a free-list mechanism for recycling IDs when `HG_(dieWS)()` marks a set dead. Small fixed-size move-to-front caches accelerate common `add`, `delete`, `intersect`, and `minus` queries.

## Important APIs and Data Structures

- Public constructor/destructor and stats APIs: `HG_(newWordSetU)()`, `HG_(deleteWordSetU)()`, `HG_(cardinalityWSU)()`, and `HG_(ppWSUstats)()`.
- Public set APIs: `HG_(emptyWS)()`, `HG_(addToWS)()`, `HG_(delFromWS)()`, `HG_(unionWS)()`, `HG_(intersectWS)()`, `HG_(minusWS)()`, `HG_(isEmptyWS)()`, `HG_(isSingletonWS)()`, `HG_(anyElementOfWS)()`, `HG_(cardinalityWS)()`, `HG_(elemWS)()`, `HG_(doubletonWS)()`, `HG_(singletonWS)()`, `HG_(isSubsetOf)()`, `HG_(plausibleWS)()`, `HG_(saneWS_SLOW)()`, `HG_(ppWS)()`, `HG_(getPayloadWS)()`, and `HG_(dieWS)()`.
- `WordVec` is the canonical sorted payload: an owner `WordSetU*`, a `UWord* words` array, and a size.
- `struct _WordSetU` stores allocator callbacks, `vec2ix` (`WordVec* -> WordSet`), `ix2vec` (`WordSet -> WordVec*`), free-list state for dead IDs, the cached empty-set ID, operation caches, and counters for stats.
- `WCache` is a small operation-result cache made of `WCacheEnt { arg1, arg2, res }`, with dynamic size bounded by `N_WCACHE_STAT_MAX`.
- Internal helpers include `new_WV_of_size()`, `delete_WV()`, `cmp_WordVecs_for_FM()`, `ensure_ix2vec_space()`, `is_dead()`, `do_ix2vec()`, `do_ix2vec_with_dead()`, and `add_or_dealloc_WordVec()`.

## Control Flow

Creating a universe with `HG_(newWordSetU)()` records the supplied allocator/deallocator, creates `vec2ix` with `cmp_WordVecs_for_FM()` as the key comparator, initializes caches, constructs the zero-length `WordVec`, interns it, and stores its ID as `wsu->empty`. The implementation expects the empty set to become ID 0.

All live set IDs are resolved through `do_ix2vec()`, which checks bounds, rejects dead entries, and verifies that the payload belongs to the supplied universe. `do_ix2vec_with_dead()` is similar but returns `NULL` for an already-dead ID, allowing `HG_(dieWS)()` to be idempotent.

Interning flows through `add_or_dealloc_WordVec()`. It first looks for an equal vector in `vec2ix`; if found, it deletes the newly built vector and returns the existing ID. If not found, it either reuses an ID from the `ix2vec_free` linked list or expands `ix2vec` and appends a new entry, then inserts the vector into `vec2ix`.

Element and set operations keep payloads sorted in ascending `UWord` order. `addToWS()` inserts one word if absent; `delFromWS()` removes one word if present; `doubletonWS()` creates a one- or two-element canonical vector; `unionWS()`, `intersectWS()`, and `minusWS()` use merge-style two-pointer scans over sorted arrays. New results are always passed through `add_or_dealloc_WordVec()` so identical results share one ID.

The operation caches are checked before the more expensive operations for add, delete, intersection, and subtraction. Cache entries are move-to-front on hits and inserted at the front on updates. Intersections normalize `(ws1, ws2)` ordering because the operation is commutative.

`HG_(dieWS)()` removes a non-empty live set from `vec2ix`, deletes its `WordVec`, threads its `ix2vec` slot into the free list, and clears all operation caches. The empty set is never killed. Future interning can recycle the numeric ID, which is why the header warns against retaining dead `WordSet` IDs or payload pointers.

## Dependencies

This file depends on Valgrind public tool headers for base types, assertions, basic libc routines, printing, thread-state types, and `WordFM`. It depends on `hg_basics.h` for Helgrind naming/allocation conventions and on `hg_wordset.h` for the public declarations it implements.

The key external dependency is `WordFM`, which provides finite-map lookup, insertion, deletion, iteration deletion, and comparator-based canonicalization of `WordVec` keys. The implementation also relies on caller-supplied allocation callbacks matching Valgrind-style no-fail allocation and deallocation behavior.

## Integration Points

`hg_main.c` creates `univ_lsets` for thread locksets and `univ_laog` for lock-order graph adjacency. It calls `addToWS()`, `delFromWS()`, `elemWS()`, `getPayloadWS()`, `isSubsetOf()`, `singletonWS()`, `emptyWS()`, `cardinalityWS()`, `cardinalityWSU()`, `dieWS()`, and `ppWSUstats()` on these universes.

Because `WordSet` is just an opaque integer ID scoped to one `WordSetU`, all callers must pass IDs back to the same universe that created them. `getPayloadWS()` exposes the internal array directly for fast iteration, so callers must not kill or mutate the set while using the returned pointer.

Stats emitted by `HG_(ppWSUstats)()` are consumed by Helgrind's final stats path to diagnose lockset and lock-order graph performance. `HG_(dieWS)()` is used by the lock-order graph garbage collector to reclaim unreferenced adjacency sets.

## Risks

The largest correctness risk is dangling `WordSet` reuse. Once `HG_(dieWS)()` recycles an ID, stale users can silently refer to a different set if the ID has been reused; if it has not been reused, assertions may catch it as dead. Stale payload pointers returned by `getPayloadWS()` are also unsafe after `dieWS()` or after operations that can trigger graph garbage collection in callers.

`WordSet` IDs are scoped to a universe, but the type itself does not encode that. Passing an ID to the wrong `WordSetU` can trip owner assertions or, in unlucky cases, behave incorrectly if IDs and owners appear plausible.

The implementation assumes all `WordVec` payloads are strictly sorted with no duplicates. Any operation that builds an unsorted vector would break canonical comparison, membership scans, and merge algorithms.

`cardinalityWSU()` counts allocated ID slots including dead entries, not live sets only. Callers using it as an array bound must be prepared for dead slots and use the correct lookup path.

Cache invalidation is intentionally coarse on `dieWS()`: all operation caches are cleared because numeric IDs can be reused. Missing an invalidation would allow stale operation results against recycled IDs.

## Test and Build Signals

Build signals include successful compilation against Valgrind `WordFM` APIs on both 32-bit and 64-bit platforms. The code uses `UWord` temporaries for map values where storing a 32-bit `WordSet` directly would be unsafe on 64-bit lookup calls.

Unit-level signals include empty set ID 0, sorted unique payloads after `singleton`, `doubleton`, `add`, `delete`, `union`, `intersect`, and `minus`, no-op behavior when adding existing elements or deleting absent ones, correct subset results, and stable canonicalization where equal sets return equal IDs.

Lifecycle tests should cover deleting a universe, `dieWS()` on empty, live, and already-dead sets, ID reuse from `ix2vec_free`, cache correctness before and after `dieWS()`, and assertions from `saneWS_SLOW()` on malformed or wrong-universe usage.

Performance signals include useful cache hit rates in `ppWSUstats()`, no unbounded growth when callers garbage-collect with `dieWS()`, and acceptable cost for merge operations over common Helgrind lockset sizes.
